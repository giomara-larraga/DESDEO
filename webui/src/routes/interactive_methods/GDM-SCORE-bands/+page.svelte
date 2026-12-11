<script lang="ts">
	/**
	 * +page.svelte (GDM-SCORE-bands method)
	 *
	 * @author Stina (Functionality) <palomakistina@gmail.com>
	 * @author Giomara Larraga (Base structure) <glarragw@jyu.fi>
	 * @created December 2025
	 *
	 * @description
	 * Group decision making interface using SCORE-bands method.
	 * Handles consensus phase (band voting) and decision phase (solution voting).
	 *
	 * @props
	 * @property {Object} data - Contains authentication token, group info, and problem data.
	 * @property {string} data.refreshToken - JWT refresh token for authentication.
	 * @property {GroupPublic} data.group - Group information including members and owner.
	 * @property {ProblemInfo} data.problem - Optimization problem definition and metadata.
	 *
	 * @features
	 * - Real-time collaboration via WebSocket
	 * - Two-phase process: consensus reaching and decision phase
	 * - SCORE-bands visualization for voting in consensus reaching phase
	 * - Parallel coordinates visualization for solution voting in decision phase
	 * - Configuration panel for method parameters (number of solutions, clusters, etc.) (group owner only)
	 * - History browser with possibility to revert to chosen iteration (group owner only)
	 * - Role-based access control (group owner vs decision makers)
	 * - Cluster visibility controls with solution count display
	 * - Agreement calculation and consensus indicators (axis colors)
	 * - Voted bands visible in bar chart visualization
	 * - Solution table with detailed objective and decision variable values for decision phase
	 *
	 * @dependencies
	 * - ScoreBands: Main visualization component for SCORE-bands method
	 * - ParallelCoordinates: Visualization for solution comparison
	 * - ScoreBandsSolutionTable: Table component for displaying solution details
	 * - HistoryBrowser: Component for browsing iteration history
	 * - ConfigPanel: Configuration interface for method parameters
	 * - WebSocketService: Real-time communication service for collaboration
	 * - Button: UI component for actions and controls
	 * - Alert: For displaying error messages and notifications
	 * - createObjectiveDimensions: Helper for visualization data transformation
	 * - Helper functions: drawVotesChart, calculateAxisAgreement, generate_axis_options, etc.
	 *
	 * @notes
	 * - WebSocket connection is established automatically when component mounts
	 * - User roles are determined from group membership and ownership
	 * - State is managed using Svelte's reactive $state and $derived declarations
	 * - Real-time updates are handled through WebSocket message processing
	 * - Consensus is calculated based on agreement thresholds and vote patterns
	 *
	 * @phases
	 * 1. Band Voting Phase (CRP):
	 *    - Decision makers vote on preferred objective value bands
	 *    - SCORE-bands visualization shows clusters and voting interface
	 *    - Real-time consensus tracking with agreement indicators
	 *    - Configuration panel allows adjusting method parameters
	 *
	 * 2. Solution Voting Phase (Decision phase):
	 *    - Activated after API returns different data without bands, meaning there are under 10 solutions
	 *    - Parallel coordinates show solutions within agreed bands
	 *    - Decision makers vote on specific solutions
	 *    - Final solution selected based on voting results
	 */

	import { Button } from '$lib/components/ui/button';
	import ScoreBands from '$lib/components/visualizations/score-bands/score-bands.svelte';
	import ParallelCoordinates from '$lib/components/visualizations/parallel-coordinates/parallel-coordinates.svelte';
	import ScoreBandsSolutionTable from './components/score-bands-solution-table.svelte';
	import ClusterBandTable from '$lib/components/custom/score-bands-table/solution-table.svelte';
	import HistoryBrowser from './components/history-browser.svelte';
	import ConfigPanel from './components/config-panel.svelte';
	import { onMount, onDestroy } from 'svelte';
	import type {
		GroupPublic,
		GroupSessionPublic,
		ProblemInfo,
		GDMSCOREBandsResponse,
		GDMSCOREBandsDecisionResponse,
		SCOREBandsResult,
		SCOREBandsConfig,
		GDMSCOREBandsFinalSelection,
		SCOREBandsGDMConfig
	} from '$lib/gen/endpoints/DESDEOFastAPI';
	import { auth } from '../../../stores/auth';
	import { errorMessage } from '../../../stores/uiState';
	import Alert from '$lib/components/custom/notifications/alert.svelte';
	import { createObjectiveDimensions } from '$lib/helpers/visualization-data-transform';

	import { openConfirmDialog } from '$lib/components/custom/dialogs/dialogs';

	import { WebSocketService } from './websocket-store';
	import Users from '@lucide/svelte/icons/users';

	import {
		drawVotesChart,
		callGSCOREBandsAPI,
		calculateAxisAgreement,
		generate_axis_options,
		generate_cluster_colors,
		calculateScales
	} from './helper-functions';
	import ScoreBandsLeftSidebar from './components/score-bands-left-sidebar.svelte';
	import ScoreBandsRightSidebar from './components/score-bands-right-sidebar.svelte';

	type GdmPhase = 'learning' | 'consensus' | 'decision';
	type ScoreBandsHistoryItem =
		| (GDMSCOREBandsResponse & { phase?: 'learning' | 'consensus' })
		| (GDMSCOREBandsDecisionResponse & { phase?: 'decision' });

	type LearningNote = {
		id: string;
		targetType: 'band' | 'sub-band' | 'solution';
		targetId: string;
		text: string;
		createdAt: string;
	};

	type RestartPhase = 'learning' | 'consensus' | 'decision';

	let isRestarting = $state(false);

	let restartNotice = $state<string | null>(null);

	let learningState = $state({
		selectedBand: null as number | null,
		savedBands: [] as number[],
		comparedBands: [] as number[],
		notes: [] as LearningNote[]
	});
	let learningProgress = $state({
		completedUserIds: [] as number[],
		startedAt: null as string | null,
		durationSeconds: 900,
		lastWarningAt: null as string | null,
		lastWarningMessage: null as string | null
	});
	let learningNotice = $state<string | null>(null);
	let ownerWarningMessage = $state('');
	let isMarkingLearningComplete = $state(false);
	let isWarningUsers = $state(false);
	let isAdvancingToConsensus = $state(false);
	let isAdvancingToDecision = $state(false);
	let isContinuingConsensus = $state(false);
	let learningNowMs = $state(Date.now());
	let learningClockTimer: ReturnType<typeof setInterval> | null = null;

	let minimumVotes = $state(1);
	let selectedMinimumVotes = $state(1);
	let isUpdatingMinimumVotes = $state(false);
	let minimumVotesIterationId = $state<number | null>(null);

	let decisionNotice = $state<string | null>(null);

	type PersonalExplorationFrame = {
		stateId: number;
		parentClusterId: number;
		result: SCOREBandsResult;
	};

	let personalExplorationStack = $state<PersonalExplorationFrame[]>([]);

	let isExploringBand = $state(false);

	let activeLearningScoreBandsResult = $derived.by(() => {
		if (isLearningPhase && personalExplorationStack.length > 0) {
			return personalExplorationStack[personalExplorationStack.length - 1].result;
		}

		return scoreBandsResult;
	});

	let decisionObjectiveDimensions = $derived.by(() => {
		if (!data.problem?.objectives) {
			return [];
		}

		const defaultDimensions = createObjectiveDimensions(data.problem);

		if (lastScoreBandsObjectiveOrder.length === 0) {
			return defaultDimensions;
		}

		const dimensionsByIdentifier = new Map(
			defaultDimensions.flatMap((dimension) => {
				const entries: [string, (typeof defaultDimensions)[number]][] = [];

				if (dimension.name) {
					entries.push([dimension.name, dimension]);
				}

				if (dimension.symbol) {
					entries.push([dimension.symbol, dimension]);
				}

				return entries;
			})
		);

		const orderedDimensions = lastScoreBandsObjectiveOrder
			.map((objectiveName) => dimensionsByIdentifier.get(objectiveName))
			.filter(
				(dimension): dimension is (typeof defaultDimensions)[number] => dimension !== undefined
			);

		/*
		 * Keep any dimensions that SCORE Bands did not return,
		 * although normally every objective should be present.
		 */
		const alreadyIncluded = new Set(
			orderedDimensions.map((dimension) => dimension.symbol ?? dimension.name)
		);

		const remainingDimensions = defaultDimensions.filter(
			(dimension) => !alreadyIncluded.has(dimension.symbol ?? dimension.name)
		);

		return [...orderedDimensions, ...remainingDimensions];
	});

	const {
		data
	}: {
		data: {
			refreshToken: string;
			group: GroupPublic;
			groupSession: GroupSessionPublic;
			problem: ProblemInfo;
		};
	} = $props();

	// User authentication
	let userId = $auth.user?.id;
	let isOwner = $state(false);
	let isDecisionMaker = $state(false);

	// Initialize user roles
	$effect(() => {
		isOwner = userId === data.group.owner_id;
		isDecisionMaker = (data.group.users ?? []).some((member: any) => member.id === userId);
	});

	// WebSocket service for real-time updates
	let wsService: WebSocketService | null = $state(null);

	//
	let data_loaded = $state(false);
	let loading_error: string | null = $state(null);

	// State of votes, confirms, and related data
	let vote_confirmed = $state(false);
	let votes_and_confirms = $state({
		confirms: [] as number[],
		votes: {} as Record<string, number>,
		phase: 'learning' as GdmPhase,
		minimum_votes: null as number | null,

		completed_user_ids: [] as number[],
		started_at: null as string | null,
		duration_seconds: 900 as number | null,
		last_warning_at: null as string | null,
		last_warning_message: null as string | null,

		learning_completed_user_ids: [] as number[],
		learning_started_at: null as string | null,
		learning_duration_seconds: 900 as number | null,
		learning_last_warning_at: null as string | null,
		learning_last_warning_message: null as string | null
	});
	// If user has voted, usersVote is the id they voted for. If not, null.
	let usersVote: number | null = $derived.by(() => {
		if (userId == null) {
			return null;
		}

		const userKey = String(userId);

		if (Object.prototype.hasOwnProperty.call(votes_and_confirms.votes, userKey)) {
			return votes_and_confirms.votes[userKey];
		}

		return null;
	});
	const totalVoters = $derived((data.group.users ?? []).length);
	let have_all_voted = $derived.by(() => {
		return totalVoters === Object.keys(votes_and_confirms.votes || {}).length;
	});
	let have_all_confirmed = $derived.by(() => {
		return totalVoters === votes_and_confirms.confirms.length;
	});

	/*$effect(() => {
		if (userId) {
			vote_confirmed = votes_and_confirms.confirms.includes(userId);
		} else {
			vote_confirmed = false;
		}
	});*/

	let votes_per_cluster: Record<number, number> = $derived.by(() => {
		const counts: Record<number, number> = {};

		Object.values(votes_and_confirms.votes).forEach((clusterId) => {
			if (!SCOREBands.clusterIds.includes(clusterId)) {
				console.warn('Ignoring vote for unknown cluster:', clusterId);
				return;
			}

			counts[clusterId] = (counts[clusterId] ?? 0) + 1;
		});

		return counts;
	});

	let maximumBandVotes = $derived(Math.max(0, ...Object.values(votes_per_cluster)));

	// Per-decision-maker voting status, used by the owner to monitor progress.
	type VoterStatus = {
		id: number;
		username: string;
		votedClusterId: number | null;
		votedSolutionIndex: number | null;
		hasVoted: boolean;
		hasConfirmed: boolean;
	};

	let voterStatuses: VoterStatus[] = $derived.by(() => {
		const confirmedIds = new Set((votes_and_confirms.confirms ?? []).map(Number));

		return (data.group.users ?? []).map((member) => {
			const userKey = String(member.id);
			const hasVoted = Object.prototype.hasOwnProperty.call(votes_and_confirms.votes, userKey);

			const vote = hasVoted ? votes_and_confirms.votes[userKey] : null;

			return {
				id: member.id,
				username: member.username,

				votedClusterId: isConsensusPhase ? vote : null,
				votedSolutionIndex: isDecisionPhase ? vote : null,

				hasVoted,
				hasConfirmed: confirmedIds.has(Number(member.id))
			};
		});
	});

	function setOwnerWarningMessage(value: string) {
		ownerWarningMessage = value;
	}

	function voteForSelectedBand() {
		return vote(selected_band);
	}
	function getClusterVoteCount(clusterId: number): number {
		return votes_per_cluster[clusterId] ?? 0;
	}

	function getClusterVotePercent(clusterId: number): number {
		if (totalVoters === 0) return 0;
		return Math.round((getClusterVoteCount(clusterId) / totalVoters) * 100);
	}

	function getConsensusLabel(axisName: string): string {
		const status = axis_agreement?.[axisName];

		if (status === 'agreement') return 'Agreement';
		if (status === 'disagreement') return 'Disagreement';
		return 'Neutral';
	}

	function getConsensusClasses(axisName: string): string {
		const status = axis_agreement?.[axisName];

		if (status === 'agreement') return 'text-green-700';
		if (status === 'disagreement') return 'text-red-700';
		return 'text-muted-foreground';
	}

	// Calculate axis agreement when everyone has voted
	let axis_agreement = $derived.by(() => {
		// Only calculate if we're in consensus phase and have the necessary data
		if (!isConsensusPhase || !SCOREBands.medians || !SCOREBands.scales) {
			return {};
		}

		const votesCount = Object.keys(votes_and_confirms.votes || {}).length;

		// Calculate when everyone has voted
		if (votesCount === totalVoters) {
			/*console.log('[axis agreement input]', {
				rawVotes: votes_and_confirms.votes,

				mappedVotes: votes_and_confirms.votes,

				clusterIds: SCOREBands.clusterIds,

				medians: SCOREBands.medians,

				scales: SCOREBands.scales
			});
			*/
			return calculateAxisAgreement(
				votes_and_confirms,
				SCOREBands.medians,
				SCOREBands.scales,
				0.1, // agreement threshold
				0.3 // disagreement threshold
			);
		}

		return {}; // Return empty object when conditions aren't met
	});

	// Iteration info: history, current iteration, phase, etc.
	let history: ScoreBandsHistoryItem[] = $state([]);
	let currentPhase = $state<GdmPhase>('learning');
	let phase = $state('Learning Phase');

	let isLearningPhase = $derived(phase === 'Learning Phase');
	let isDecisionPhase = $derived(phase === 'Decision Phase');
	let isConsensusPhase = $derived(phase === 'Consensus Reaching Phase');
	let learningCompletedCount = $derived(learningProgress.completedUserIds.length);
	let hasCompletedLearning = $derived.by(() => {
		if (userId === undefined || userId === null) {
			return false;
		}

		return learningProgress.completedUserIds.map(String).includes(String(userId));
	});
	let allDecisionMakersFinishedLearning = $derived(learningCompletedCount === totalVoters);
	let learningDeadlineMs = $derived.by(() => {
		if (!learningProgress.startedAt) {
			return null;
		}

		const startedAtMs = new Date(learningProgress.startedAt).getTime();
		if (Number.isNaN(startedAtMs)) {
			return null;
		}

		return startedAtMs + learningProgress.durationSeconds * 1000;
	});
	let learningSecondsRemaining = $derived.by(() => {
		if (!learningDeadlineMs) {
			return null;
		}

		return Math.max(0, Math.ceil((learningDeadlineMs - learningNowMs) / 1000));
	});
	let learningTimeLabel = $derived.by(() => {
		if (learningSecondsRemaining === null) {
			return 'Not started';
		}

		return formatDuration(learningSecondsRemaining);
	});

	let availableRestartPhases = $derived.by(() => {
		const phases = new Set<RestartPhase>();

		for (const item of history) {
			if (item.phase === 'learning') {
				phases.add('learning');
			}

			if (item.phase === 'consensus') {
				phases.add('consensus');
			}

			if (item.phase === 'decision') {
				phases.add('decision');
			}
		}

		/*
		 * If the SCORE Bands process has been initialized,
		 * learning necessarily existed.
		 */
		if (history.length > 0) {
			phases.add('learning');
		}

		/*
		 * The currently active phase also necessarily exists,
		 * even if older API history entries do not contain
		 * the phase property.
		 */
		if (isConsensusPhase) {
			phases.add('consensus');
		}

		if (isDecisionPhase) {
			phases.add('consensus');
			phases.add('decision');
		}

		return phases;
	});

	//let iteration_id = $state(0); // for header and fetch_score_bands

	let groupIterationId = $state<number | null>(null); //Group iteration id from backend, used for history browser and fetch_score_bands
	let latestIteration = $state<number | null>(null); //SCOREBandsGDMResult.iteration

	// current iteration data for consensus reaching phase, when bands exist
	let scoreBandsResult: SCOREBandsResult | null = $state(null);

	let lastScoreBandsObjectiveOrder: string[] = $state([]);

	// Configuration and latestIteration are used in initialization and configPanel
	//let latestIteration: number | null = $state(null);
	let scoreBandsConfig: SCOREBandsConfig = $state({
		clustering_algorithm: {
			name: 'KMeans',
			n_clusters: 5
		},
		distance_formula: 1,
		distance_parameter: 0.05,
		use_absolute_correlations: false,
		include_solutions: false,
		include_medians: true,
		interval_size: 0.95
	});
	// Current iteration data for decision phase, when solutions exist and not bands
	let decisionResult: GDMSCOREBandsFinalSelection | null = $state(null);

	// Derived state to determine which phase we're in, for conditional component rendering
	//let isDecisionPhase = $derived(phase === 'Decision Phase');
	//let isConsensusPhase = $derived(phase === 'Consensus Reaching Phase');

	// Map raw objective keys to display labels for SCORE-bands axes.
	// Prefer objective.name for readability, but keep robust fallbacks.
	let objectiveDisplayMap = $derived.by(() => {
		const map: Record<string, string> = {};
		(data.problem.objectives || []).forEach((objective: any) => {
			const displayLabel = objective.name || objective.symbol;
			if (!displayLabel) return;

			if (objective.name) {
				map[objective.name] = displayLabel;
			}
			if (objective.symbol) {
				map[objective.symbol] = displayLabel;
			}
		});
		return map;
	});

	// Data from scoreBandsResult stored in format that is actually used in UI
	let SCOREBands = $derived.by(() => {
		const result = isLearningPhase ? activeLearningScoreBandsResult : scoreBandsResult;

		if (!result) {
			return {
				rawAxisNames: [] as string[],
				axisNames: [] as string[],
				clusterIds: [] as number[],
				axisPositions: [] as number[],
				axisSigns: [] as number[],
				axisDirections: [] as ('min' | 'max')[],
				axisUnits: [] as string[],
				axisDescriptions: [] as string[],
				data: [] as number[][],
				bands: {},
				medians: {},
				scales: undefined,
				solutions_per_cluster: {} as Record<string, number>
			};
		}
		const rawAxisNames = result.ordered_dimensions;
		const displayAxisNames = rawAxisNames.map(
			(axisName) => objectiveDisplayMap[axisName] || axisName
		);

		const remapAxisKeyedObject = <T,>(
			obj: Record<string, Record<string, T>>
		): Record<string, Record<string, T>> => {
			return Object.fromEntries(
				Object.entries(obj).map(([clusterId, axisValues]) => [
					clusterId,
					Object.fromEntries(
						Object.entries(axisValues).map(([axisName, value]) => [
							objectiveDisplayMap[axisName] || axisName,
							value
						])
					)
				])
			);
		};

		const rawScales = calculateScales(data.problem, result);
		const remappedScales = displayAxisNames.reduce(
			(acc, displayAxisName, index) => {
				const rawAxisName = rawAxisNames[index];
				acc[displayAxisName] = rawScales[rawAxisName] || rawScales[displayAxisName] || [0, 1];
				return acc;
			},
			{} as Record<string, [number, number]>
		);

		const derivedData = {
			rawAxisNames,
			axisNames: displayAxisNames,
			clusterIds: Object.keys(result.bands)
				.sort((a, b) => parseInt(a) - parseInt(b))
				.map((id) => Number(id)),
			// Convert axis_positions dict to ordered array
			axisPositions: rawAxisNames.map((objName) => result?.axis_positions[objName]) as number[],

			// TODO: Visualization used axisSigns, but is the info from backend or user in UI? "Flip axes" -checkbox?
			axisSigns: new Array(rawAxisNames.length).fill(1),
			axisDirections: rawAxisNames.map((axisName) => {
				const objective = data.problem.objectives?.find(
					(obj) => obj.name === axisName || obj.symbol === axisName
				);
				if (objective) {
					return objective.maximize ? 'max' : 'min';
				}
				return 'min'; // Default to 'min' if not found
			}),
			axisUnits: rawAxisNames.map((axisName) => {
				const objective = data.problem.objectives?.find(
					(obj) => obj.name === axisName || obj.symbol === axisName
				);
				if (objective) {
					return objective.unit || '';
				}
				return ''; // Default to empty string if not found
			}),
			axisDescriptions: rawAxisNames.map((axisName) => {
				const objective = data.problem.objectives?.find(
					(obj) => obj.name === axisName || obj.symbol === axisName
				);
				if (objective) {
					return objective.description || '';
				}
				return ''; // Default to empty string if not found
			}),

			data: [], // TODO: This could be filled with solution data, if it will be a thing later. Visualization might not work: copy-paste from old function, not tested.
			bands: remapAxisKeyedObject(result.bands),
			medians: remapAxisKeyedObject(result.medians),
			scales: remappedScales,
			solutions_per_cluster: result.cardinalities
		};

		//('bands:', result.bands);
		//console.log('band keys:', Object.keys(result.bands));
		//console.log('clusters:', result.clusters);
		return derivedData;
	});

	// Visualization options with checkboxes
	let show_bands = $state(true);
	let show_solutions = $state(false); // Disabled and hidden for now - no individual solutions
	let show_medians = $state(false); // Hide medians by default

	function canRestartToPhase(targetPhase: RestartPhase): boolean {
		if (!isOwner) {
			return false;
		}

		return availableRestartPhases.has(targetPhase);
	}

	function setClusterVisibility(clusterId: number, visible: boolean) {
		cluster_visibility_map[clusterId] = visible;
	}

	function setShowBands(value: boolean) {
		if (value || canToggleBands()) {
			show_bands = value;
		}
	}

	function setShowMedians(value: boolean) {
		if (value || canToggleMedians()) {
			show_medians = value;
		}
	}

	// Helper functions to prevent deselecting all visualization options
	function canToggleBands() {
		// Can toggle bands off only if medians would remain on
		return !show_bands || show_medians || show_solutions;
	}

	function canToggleMedians() {
		// Can toggle medians off only if bands would remain on
		return !show_medians || show_bands || show_solutions;
	}

	// options for drawing score bands
	let options = $derived.by(() => {
		return {
			bands: show_bands,
			solutions: show_solutions,
			medians: show_medians
		};
	});

	let usersConsensusBandId = $derived.by(() => {
		if (!isConsensusPhase || usersVote === null) {
			return null;
		}
		return usersVote;
	});

	// Cluster visibility controls
	let cluster_visibility_map: Record<number, boolean> = $state({});

	// Helper function to initialize all clusters as visible
	/*function clusters_to_visible() {
		if (SCOREBands && SCOREBands.clusterIds.length > 0) {
			SCOREBands.clusterIds.forEach((clusterId) => {
				cluster_visibility_map[clusterId] = true;
			});
		}
	}*/

	// Update cluster visibility when groups data changes
	$effect(() => {
		if (SCOREBands && SCOREBands.clusterIds.length > 0) {
			// Initialize all clusters as visible if not already set
			SCOREBands.clusterIds.forEach((clusterId) => {
				if (!(clusterId in cluster_visibility_map)) {
					cluster_visibility_map[clusterId] = true;
				}
			});
			// Remove clusters that no longer exist in the data
			Object.keys(cluster_visibility_map).forEach((clusterId) => {
				if (!SCOREBands.clusterIds.includes(Number(clusterId))) {
					delete cluster_visibility_map[Number(clusterId)];
				}
			});
		}
	});

	// Axis order control
	// TODO: not used now. Remove if unnecessary, use if needed
	let custom_axis_order: number[] = $state([]);
	let use_custom_order = $state(false);

	// For SCORE bands, the axisNames from the result are already in optimal order,
	// so we use the default sequential order [0, 1, 2, ...] unless custom order is specified
	let effective_axis_order = $derived.by(() => {
		const axisCount = SCOREBands.axisNames.length;
		if (use_custom_order && custom_axis_order.length === axisCount) {
			return custom_axis_order;
		}
		// Default sequential order [0, 1, 2, ...] is counted in component, no need here
		return [];
	});

	// visualization options not decided by user
	let cluster_colors = $derived(
		SCOREBands.clusterIds.length > 0 ? generate_cluster_colors(SCOREBands.clusterIds) : {}
	);

	let clusterBandRows = $derived.by(() => {
		if (
			!(isLearningPhase || isConsensusPhase) ||
			!SCOREBands.clusterIds.length ||
			!SCOREBands.scales ||
			!SCOREBands.bands ||
			!SCOREBands.medians
		) {
			return [];
		}

		const axisNames = SCOREBands.axisNames;

		return Object.keys(SCOREBands.bands).map((clusterId) => {
			const objectiveRanges: Record<string, any> = {};

			axisNames.forEach((axisName) => {
				const bandRange = SCOREBands.bands[clusterId]?.[axisName];
				const median = SCOREBands.medians[clusterId]?.[axisName];
				const axisScale = SCOREBands.scales?.[axisName];

				if (!bandRange || median === undefined) return;
				if (!axisScale || axisScale.length !== 2) return;

				const scaleMin = Math.min(axisScale[0], axisScale[1]);
				const scaleMax = Math.max(axisScale[0], axisScale[1]);

				objectiveRanges[axisName] = {
					min: Math.min(bandRange[0], bandRange[1]),
					max: Math.max(bandRange[0], bandRange[1]),
					median,
					scaleMin,
					scaleMax
				};
			});

			return {
				id: Number(clusterId),
				label: `Band ${clusterId}`,
				color: cluster_colors[Number(clusterId)] || '#64748b',
				numSolutions: SCOREBands.solutions_per_cluster[clusterId] ?? 0,
				objectiveRanges
			};
		});
	});

	let axis_options = $derived(
		SCOREBands.axisNames.length > 0
			? generate_axis_options(SCOREBands.axisNames, axis_agreement)
			: []
	);

	// Selection state
	let selected_band: number | null = $state(null);
	let selected_axis: number | null = $state(null); // not used, axis selection commented out
	let selected_solution: number | null = $state(null); // for decision phase

	let selectedBandSolutionCount = $derived(
		learningState.selectedBand === null
			? 0
			: (SCOREBands.solutions_per_cluster[learningState.selectedBand] ?? 0)
	);

	let requiredClusterCount = $derived(SCOREBands.clusterIds.length);

	let cannotZoomIntoSelectedBand = $derived(
		learningState.selectedBand !== null && selectedBandSolutionCount <= requiredClusterCount
	);

	// Selection handlers
	function selectLearningBand(clusterId: number | null) {
		learningState.selectedBand = clusterId;
	}

	function isBandVisible(clusterId: number | null): boolean {
		if (clusterId === null) return true;
		return cluster_visibility_map[clusterId] !== false;
	}

	function toggleSavedBand(clusterId: number) {
		learningState.savedBands = learningState.savedBands.includes(clusterId)
			? learningState.savedBands.filter((id) => id !== clusterId)
			: [...learningState.savedBands, clusterId];
	}

	function toggleCompareBand(clusterId: number) {
		if (learningState.comparedBands.includes(clusterId)) {
			learningState.comparedBands = learningState.comparedBands.filter((id) => id !== clusterId);
			return;
		}

		if (learningState.comparedBands.length >= 3) return;

		learningState.comparedBands = [...learningState.comparedBands, clusterId];
	}

	function backOneExplorationLevel() {
		if (personalExplorationStack.length === 0) {
			return;
		}

		personalExplorationStack = personalExplorationStack.slice(0, -1);

		learningState.selectedBand = null;
		cluster_visibility_map = {};
	}

	function exitPersonalExploration() {
		personalExplorationStack = [];
		learningState.selectedBand = null;
		cluster_visibility_map = {};
	}

	function handle_band_select(clusterId: number | null) {
		if (!isBandVisible(clusterId)) {
			return;
		}
		selected_band = clusterId;
	}

	function handle_axis_select(axisIndex: number | null) {
		// TODO: Waiting until there is need to select an axis. Should happen if user will be able to move axes later.
		// selected_axis = axisIndex;
	}

	function handle_solution_select(index: number | null) {
		selected_solution = index;
	}

	// Check if group decision is reached
	let isGroupDecisionReached = $derived.by(() => {
		return !!(
			decisionResult?.winner_solution_objectives &&
			Object.keys(decisionResult.winner_solution_objectives).length > 0
		);
	});

	$effect(() => {
		if (learningState.selectedBand !== null && !isBandVisible(learningState.selectedBand)) {
			learningState.selectedBand = null;
		}

		if (selected_band !== null && !isBandVisible(selected_band)) {
			selected_band = null;
		}
	});

	// Get the index of the winning solution
	let winnerSolutionIndex = $derived.by(() => {
		if (
			!isGroupDecisionReached ||
			!decisionResult?.solution_objectives ||
			!decisionResult?.winner_solution_objectives
		) {
			return null;
		}

		// Find which solution matches the winner objectives
		const objectives = decisionResult.solution_objectives;
		const winnerObjectives = decisionResult.winner_solution_objectives;
		const numSolutions = Object.values(objectives)[0]?.length || 0;

		for (let i = 0; i < numSolutions; i++) {
			let matches = true;
			for (const [objName, winnerValue] of Object.entries(winnerObjectives)) {
				if (objectives[objName] && objectives[objName][i] !== winnerValue) {
					matches = false;
					break;
				}
			}
			if (matches) return i;
		}
		return 0; // fallback to first solution if no exact match found
	});

	// Transform solution data for parallel coordinates visualization in decision phase
	let decisionSolutions = $derived.by(() => {
		if (!decisionResult || !decisionResult.solution_objectives) {
			return [];
		}

		const objectives = decisionResult.solution_objectives;
		const numSolutions = Object.values(objectives)[0]?.length || 0;

		return Array.from({ length: numSolutions }, (_, index) => {
			const solution: { [key: string]: number } = {};
			Object.entries(objectives).forEach(([objectiveName, values]) => {
				solution[objectiveName] = values[index];
			});
			return solution;
		});
	});

	// Votes chart container
	let votesChartContainer: HTMLDivElement | undefined = $state();
	let waitingRefreshTimer: ReturnType<typeof setInterval> | null = null;
	let consensusVotesSyncTimer: ReturnType<typeof setInterval> | null = null;
	let isConsensusVoteSyncing = $state(false);
	let isConsensusIterationSyncing = $state(false);

	function setPhase(nextPhase: GdmPhase) {
		currentPhase = nextPhase;
		phase =
			nextPhase === 'learning'
				? 'Learning Phase'
				: nextPhase === 'consensus'
					? 'Consensus Reaching Phase'
					: 'Decision Phase';
	}

	function syncLearningMetadata(source: {
		phase?: GdmPhase;

		completed_user_ids?: Array<number | string>;
		started_at?: string | null;
		duration_seconds?: number | null;
		last_warning_at?: string | null;
		last_warning_message?: string | null;

		learning_completed_user_ids?: Array<number | string>;
		learning_started_at?: string | null;
		learning_duration_seconds?: number | null;
		learning_last_warning_at?: string | null;
		learning_last_warning_message?: string | null;
	}) {
		if (source.phase) {
			setPhase(source.phase);
		}

		const completedIds = source.learning_completed_user_ids?.length
			? source.learning_completed_user_ids
			: (source.completed_user_ids ?? []);

		learningProgress.completedUserIds = completedIds.map(Number).filter(Number.isFinite);

		/*console.log('Learning completion state:', {
			currentUserId: userId,
			completedUserIds: learningProgress.completedUserIds,
			hasCurrentUserCompleted: learningProgress.completedUserIds
				.map(String)
				.includes(String(userId))
		});*/

		learningProgress.startedAt = source.learning_started_at ?? source.started_at ?? null;

		learningProgress.durationSeconds =
			source.learning_duration_seconds ?? source.duration_seconds ?? 900;

		learningProgress.lastWarningAt =
			source.learning_last_warning_at ?? source.last_warning_at ?? null;

		learningProgress.lastWarningMessage =
			source.learning_last_warning_message ?? source.last_warning_message ?? null;

		if (learningProgress.lastWarningMessage) {
			learningNotice = learningProgress.lastWarningMessage;
		}
	}
	function formatDuration(totalSeconds: number): string {
		const minutes = Math.floor(totalSeconds / 60);
		const seconds = totalSeconds % 60;
		return `${minutes}:${seconds.toString().padStart(2, '0')}`;
	}

	// Update votes chart when votes change
	$effect(() => {
		if (votesChartContainer) {
			drawVotesChart(votesChartContainer, votes_per_cluster, totalVoters, cluster_colors);
		}
	});

	$effect(() => {
		if (!isLearningPhase) {
			if (learningClockTimer) {
				clearInterval(learningClockTimer);
				learningClockTimer = null;
			}
			return;
		}

		if (!learningClockTimer) {
			learningNowMs = Date.now();
			learningClockTimer = setInterval(() => {
				learningNowMs = Date.now();
			}, 1000);
		}

		return () => {
			if (learningClockTimer) {
				clearInterval(learningClockTimer);
				learningClockTimer = null;
			}
		};
	});

	$effect(() => {
		const shouldSyncVotes = isConsensusPhase || (isDecisionPhase && !isGroupDecisionReached);

		if (!shouldSyncVotes) {
			if (consensusVotesSyncTimer) {
				clearInterval(consensusVotesSyncTimer);
				consensusVotesSyncTimer = null;
			}
			return;
		}

		if (!consensusVotesSyncTimer) {
			// Keep vote counts and "all voted" state in sync for every user
			// in active voting phases, even if websocket vote updates are missed.
			consensusVotesSyncTimer = setInterval(() => {
				if (isConsensusVoteSyncing) {
					return;
				}

				isConsensusVoteSyncing = true;
				fetch_votes_and_confirms(false).finally(() => {
					isConsensusVoteSyncing = false;
				});
			}, 2000);
		}

		return () => {
			if (consensusVotesSyncTimer) {
				clearInterval(consensusVotesSyncTimer);
				consensusVotesSyncTimer = null;
			}
			isConsensusVoteSyncing = false;
		};
	});

	$effect(() => {
		const shouldPollForNextIteration =
			isConsensusPhase || (isDecisionPhase && !isGroupDecisionReached);

		if (!shouldPollForNextIteration) {
			if (waitingRefreshTimer) {
				clearInterval(waitingRefreshTimer);
				waitingRefreshTimer = null;
			}
			isConsensusIterationSyncing = false;
			return;
		}

		if (!waitingRefreshTimer) {
			// Keep iteration header and phase in sync for every user during
			// consensus, even if websocket updates are delayed or missed.
			waitingRefreshTimer = setInterval(() => {
				if (isConsensusIterationSyncing) {
					return;
				}

				isConsensusIterationSyncing = true;
				fetch_score_bands().finally(() => {
					isConsensusIterationSyncing = false;
				});
			}, 3000);
		}

		return () => {
			if (waitingRefreshTimer) {
				clearInterval(waitingRefreshTimer);
				waitingRefreshTimer = null;
			}
			isConsensusIterationSyncing = false;
		};
	});

	onMount(async () => {
		// Initialize WebSocket connection
		if (data.group) {
			//console.log('Initializing WebSocket for group:', data.group.id);
			wsService = wsService = new WebSocketService(
				data.groupSession.id,
				'gdm-score-bands',
				data.refreshToken,
				() => {
					// This runs when connection is re-established after disconnection
					console.log('WebSocket reconnected, refreshing gdm-score-bands state...');
					// TODO: Would be nice to have a pop up message to user: 'Reconnected to server'. At least exists in GNIMBUS.
					fetch_score_bands();
					fetch_votes_and_confirms(true);
				}
			);

			// Subscribe to websocket messages
			wsService.messageStore.subscribe((store) => {
				// Handle different message types from the backend:
				const msg =
					typeof store.message === 'string' ? store.message : JSON.stringify(store.message);
				//console.log('WebSocket message received:', msg);

				if (msg.includes('UPDATE: No majority was reached')) {
					void (async () => {
						// Reset the local confirmation state.
						//vote_confirmed = false;

						// Keep selected_band / selected_solution if you want
						// the DM to see their previous choice and reconsider it.

						await fetch_votes_and_confirms(true);
						await fetch_score_bands();

						decisionNotice =
							'No majority was reached. ' + 'Please review your vote and confirm again.';
					})();

					return;
				}

				if (msg.includes('UPDATE: The final solution has been selected')) {
					void (async () => {
						try {
							await fetch_votes_and_confirms(true);

							await fetch_score_bands();

							decisionNotice = 'The group selected a final solution.';
						} catch (error) {
							console.error('Failed to refresh final decision:', error);
						}
					})();

					return;
				}
				// Handle update messages (messages don't show to user, just trigger state updates)
				if (msg.includes('UPDATE: A vote has been cast.')) {
					fetch_votes_and_confirms();
					return;
				} else if (msg.includes('NOTICE:')) {
					learningNotice = msg.replace(/NOTICE:\s*/gi, '');
					fetch_votes_and_confirms();
					return;
				} else if (msg.includes('UPDATE')) {
					fetch_votes_and_confirms(true);

					fetch_score_bands();
					//clusters_to_visible();
					return;
				}

				// Handle error messages (show error message)
				if (msg.includes('ERROR')) {
					const errMsg = msg.replace(/ERROR: /gi, '');
					errorMessage.set(`${errMsg}`);
					return;
				}
			});
		}

		await fetch_score_bands();
		await fetch_votes_and_confirms(true);

		//clusters_to_visible();
	});

	// Cleanup websocket connection when component is destroyed
	onDestroy(() => {
		if (consensusVotesSyncTimer) {
			clearInterval(consensusVotesSyncTimer);
			consensusVotesSyncTimer = null;
		}
		isConsensusVoteSyncing = false;

		if (waitingRefreshTimer) {
			clearInterval(waitingRefreshTimer);
			waitingRefreshTimer = null;
		}
		isConsensusIterationSyncing = false;

		if (learningClockTimer) {
			clearInterval(learningClockTimer);
			learningClockTimer = null;
		}

		if (wsService) {
			console.log('Closing WebSocket connection');
			wsService.close();
			wsService = null;
		}
	});

	/**
	 * Fetches current SCORE bands data and history from backend
	 */
	async function fetch_score_bands() {
		try {
			const previousIterationId = groupIterationId;
			const previousPhase = phase;

			const scoreResult = await callGSCOREBandsAPI<{ history: ScoreBandsHistoryItem[] }>(
				'fetch_score_bands',
				{
					group_session_id: data.groupSession.id,
					score_bands_config: scoreBandsConfig,
					from_iteration: latestIteration
				}
			);

			if (!scoreResult.success) {
				throw new Error(`Fetch score failed: ${scoreResult.error ?? 'Unknown error'}`);
			}

			history = scoreResult.data?.history ?? [];
			//console.log('Raw fetch_score_bands response:', scoreResult);

			//console.log('Full history received:', history);

			if (!Array.isArray(history) || history.length === 0) {
				throw new Error('SCORE Bands response contained no history entries.');
			}

			const currentResponse = history.at(-1);

			if (!currentResponse) {
				throw new Error('Could not determine the current SCORE Bands response.');
			}

			// IMPORTANT:
			// Check whether the phase changed BEFORE calling setPhase().
			//const hasPhaseChanged = previousPhase !== currentResponse.phase;

			if (currentResponse.phase === 'learning' || currentResponse.phase === 'consensus') {
				const scoreBandsResponse = currentResponse as GDMSCOREBandsResponse & {
					phase: 'learning' | 'consensus';
				};

				latestIteration = scoreBandsResponse.latest_iteration ?? null;

				const scoreBandsData = scoreBandsResponse.result as SCOREBandsResult;

				scoreBandsResult = scoreBandsData;
				lastScoreBandsObjectiveOrder = [...(scoreBandsData.ordered_dimensions ?? [])];
				scoreBandsConfig = scoreBandsData.options;
				groupIterationId = scoreBandsResponse.group_iter_id;

				setPhase(scoreBandsResponse.phase);
				decisionResult = null;

				//console.log('SCORE bands fetched successfully:', scoreBandsResponse);
			} else if (currentResponse.phase === 'decision') {
				const finalDecisionData = currentResponse.result as GDMSCOREBandsFinalSelection;

				/*
				 * The decision result does not contain SCORE Bands'
				 * ordered_dimensions. Recover the objective order from
				 * the most recent SCORE Bands history entry.
				 */
				const previousScoreBandsResponse = [...history]
					.reverse()
					.find((item) => item.phase === 'consensus' || item.phase === 'learning') as
					| (GDMSCOREBandsResponse & {
							phase: 'learning' | 'consensus';
					  })
					| undefined;

				if (previousScoreBandsResponse) {
					const previousScoreBandsResult = previousScoreBandsResponse.result as SCOREBandsResult;

					lastScoreBandsObjectiveOrder = [...(previousScoreBandsResult.ordered_dimensions ?? [])];
				}
				latestIteration = null;
				decisionResult = finalDecisionData;
				groupIterationId = currentResponse.group_iter_id;

				setPhase('decision');
				scoreBandsResult = null;

				if (
					finalDecisionData.winner_solution_objectives &&
					Object.keys(finalDecisionData.winner_solution_objectives).length > 0
				) {
					decisionNotice = 'The group selected a final solution.';
				}
				//console.log('Decision phase data fetched successfully:', currentResponse);
				//console.log('Decision phase data fetched successfully:', currentResponse);
			} else {
				throw new Error(`Unknown SCORE Bands phase: ${currentResponse.phase}`);
			}

			const iterationChanged = groupIterationId !== previousIterationId;

			const phaseChanged = phase !== previousPhase;

			// Reset band visibility only when the group iteration or phase changes.
			if (iterationChanged || phaseChanged) {
				cluster_visibility_map = {};
			}

			if (phaseChanged) {
				decisionNotice = null;
			}

			if (iterationChanged || phaseChanged) {
				selected_band = null;
				selected_solution = null;
			}

			data_loaded = true;
			loading_error = null;
		} catch (error) {
			console.error('Error in fetch_score_bands:', error);
			errorMessage.set(`${error}`);
		}
	}

	async function exploreLearningBand(clusterId: number) {
		if (isExploringBand || !isDecisionMaker || !isLearningPhase) {
			return;
		}

		const solutionCount = SCOREBands.solutions_per_cluster[clusterId] ?? 0;
		const clusterCount = SCOREBands.clusterIds.length;

		if (solutionCount < clusterCount) {
			errorMessage.set(
				`Cannot explore Band ${clusterId}: it contains only ${solutionCount} solutions, ` +
					`but ${clusterCount} clusters are required.`
			);
			return;
		}

		isExploringBand = true;

		try {
			const parent =
				personalExplorationStack.length > 0
					? personalExplorationStack[personalExplorationStack.length - 1]
					: null;

			const response = await fetch('/interactive_methods/GDM-SCORE-bands/learning/explore', {
				method: 'POST',
				headers: {
					'Content-Type': 'application/json'
				},
				body: JSON.stringify({
					group_session_id: data.groupSession.id,

					selected_cluster_id: clusterId,

					parent_state_id: parent?.stateId ?? null
				})
			});

			const payload = await response.json();

			if (!response.ok || payload.success === false) {
				throw new Error(payload.details ?? payload.error ?? 'Failed to explore band.');
			}

			const exploration = payload.data;

			if (typeof exploration?.state_id !== 'number') {
				throw new Error('The personal SCORE Bands response did not contain a state ID.');
			}

			if (!exploration.result) {
				throw new Error('The personal SCORE Bands response did not contain a result.');
			}

			personalExplorationStack = [
				...personalExplorationStack,
				{
					stateId: exploration.state_id,

					parentClusterId: clusterId,

					result: exploration.result as SCOREBandsResult
				}
			];

			learningState.selectedBand = null;

			// Reset visibility for the newly returned clusters.
			cluster_visibility_map = {};

			//console.log('Personal SCORE Bands exploration:', exploration);
		} catch (error) {
			console.error('Failed to explore learning band:', error);

			errorMessage.set(error instanceof Error ? error.message : String(error));
		} finally {
			isExploringBand = false;
		}
	}
	/**
	 * Submits user vote for selected band or solution
	 */
	async function vote(selection: number | null) {
		if (selection === null) {
			errorMessage.set('Please select a band or solution to vote for.');
			return;
		}

		let voteValue = selection;

		if (isConsensusPhase) {
			if (!SCOREBands.clusterIds.includes(selection)) {
				errorMessage.set(`Band ${selection} does not exist in the current SCORE Bands iteration.`);
				return;
			}

			// Consensus votes are actual SCORE Bands cluster IDs.
			voteValue = selection;

			/*console.log('[consensus vote]', {
				clusterId: selection,
				backendVoteValue: voteValue
			});*/
		}

		if (isDecisionPhase) {
			decisionNotice = null;
		}

		//console.log('Selection to vote for:', selection, 'Backend vote value:', voteValue);

		try {
			const voteResult = await callGSCOREBandsAPI<{
				message: string;
			}>('vote', {
				group_session_id: data.groupSession.id,

				vote: voteValue
			});

			if (voteResult.success) {
				//console.log('Voted successfully:', voteResult.data?.message);

				await fetch_votes_and_confirms();
			} else {
				throw new Error(`Vote failed: ${voteResult.error || 'Unknown error'}`);
			}
		} catch (error) {
			console.error('Error in vote:', error);

			errorMessage.set(`${error}`);
		}
	}

	async function continue_consensus() {
		if (isContinuingConsensus) {
			return;
		}

		isContinuingConsensus = true;

		try {
			const result = await callGSCOREBandsAPI<{
				message: string;
			}>('consensus/continue', {
				group_session_id: data.groupSession.id
			});

			if (!result.success) {
				throw new Error(`Continue consensus failed: ${result.error || 'Unknown error'}`);
			}

			await fetch_score_bands();
			await fetch_votes_and_confirms(true);
		} catch (error) {
			console.error('Error continuing consensus:', error);
			errorMessage.set(`${error}`);
		} finally {
			isContinuingConsensus = false;
		}
	}

	async function updateMinimumVotes() {
		if (isUpdatingMinimumVotes || !isOwner || !isConsensusPhase || !have_all_confirmed) {
			return;
		}

		if (
			!Number.isInteger(selectedMinimumVotes) ||
			selectedMinimumVotes < 1 ||
			selectedMinimumVotes > maximumBandVotes
		) {
			errorMessage.set('Invalid minimum-votes threshold.');
			return;
		}

		isUpdatingMinimumVotes = true;

		try {
			const result = await callGSCOREBandsAPI('consensus/minimum-votes', {
				group_session_id: data.groupSession.id,
				minimum_votes: selectedMinimumVotes
			});

			if (!result.success) {
				throw new Error(result.error ?? 'Failed to update minimum votes.');
			}

			minimumVotes = selectedMinimumVotes;
			await fetch_votes_and_confirms();
		} catch (error) {
			console.error('Error updating minimum votes:', error);
			errorMessage.set(String(error));
		} finally {
			isUpdatingMinimumVotes = false;
		}
	}
	/**
	 * Confirms user's current vote to proceed to next phase
	 */
	async function confirm_vote() {
		if (vote_confirmed) {
			return;
		}
		try {
			const confirmResult = await callGSCOREBandsAPI<{
				message: string;
				outcome: 'waiting' | 'ready' | 'tie' | 'winner';
			}>('confirm_vote', {
				group_session_id: data.groupSession.id
			});
			if (!confirmResult.success) {
				throw new Error(`Confirm failed: ${confirmResult.error ?? 'Unknown error'}`);
			}
			// Refresh both vote status and iteration state locally so the UI updates
			// immediately even if websocket update delivery is delayed.
			await fetch_votes_and_confirms(true);
			await fetch_score_bands();

			const outcome = confirmResult.data?.outcome;

			if (outcome === 'tie') {
				vote_confirmed = false;

				decisionNotice = 'No majority was reached. ' + 'Please review your vote and confirm again.';
			} else if (outcome === 'winner') {
				decisionNotice = 'The group selected a final solution.';
			} else if (outcome === 'ready') {
				decisionNotice =
					'All decision makers have confirmed. ' + 'Waiting for the group owner to continue.';
			} else {
				decisionNotice = null;
			}

			/*if (isConsensusPhase) {
				clusters_to_visible();
			}*/
		} catch (error) {
			console.error('Error in Confirm:', error);
			errorMessage.set(`${error}`);
		}
	}

	/**
	 * Fetches voting status and confirmations for all group members
	 */
	async function fetch_votes_and_confirms(selectVotedBand = false) {
		try {
			const result = await callGSCOREBandsAPI<typeof votes_and_confirms>('get_votes_and_confirms', {
				group_session_id: data.groupSession.id
			});

			if (result.success && result.data) {
				votes_and_confirms = result.data;
				if (result.data.phase === 'consensus' && typeof result.data.minimum_votes === 'number') {
					const savedValue = result.data.minimum_votes;
					const iterationChanged = minimumVotesIterationId !== groupIterationId;

					if (iterationChanged || minimumVotes !== savedValue) {
						minimumVotes = savedValue;
						selectedMinimumVotes = savedValue;
						minimumVotesIterationId = groupIterationId;
					}
				}
				if (userId != null) {
					vote_confirmed = votes_and_confirms.confirms.map(Number).includes(Number(userId));
				} else {
					vote_confirmed = false;
				}
				syncLearningMetadata(result.data);

				/*if (
					detectDecisionTie &&
					isDecisionPhase &&
					have_all_voted &&
					votes_and_confirms.confirms.length === 0 &&
					!isGroupDecisionReached
				) {
					decisionNotice =
						'No majority was reached. ' +
						'Please review your vote and confirm again.';
				}*/
				// If user has voted already, select the band they voted for
				// selectVotedBand parameter controls whether to update selected_band: updates happen in different situations, some should not change selected_band
				if (userId != null && selectVotedBand) {
					const userKey = String(userId);

					if (Object.prototype.hasOwnProperty.call(votes_and_confirms.votes, userKey)) {
						const vote = votes_and_confirms.votes[userKey];

						if (isDecisionPhase) {
							selected_solution = vote;
						} else if (isConsensusPhase) {
							if (SCOREBands.clusterIds.includes(vote)) {
								selected_band = vote;
							} else {
								console.warn('Persisted vote refers to an unknown cluster ID:', {
									clusterId: vote,
									clusterIds: SCOREBands.clusterIds
								});

								selected_band = null;
							}
						}
					}
				}
			} else {
				throw new Error(`Get votes and confirms failed: ${result.error || 'Unknown error'}`);
			}
		} catch (error) {
			console.error('Error in get_votes_and_confirms:', error);
			errorMessage.set(`${error}`);
		}
	}

	async function complete_learning_phase() {
		if (hasCompletedLearning || isMarkingLearningComplete) {
			return;
		}

		isMarkingLearningComplete = true;
		try {
			const result = await callGSCOREBandsAPI<typeof votes_and_confirms>('learning/complete', {
				group_session_id: data.groupSession.id
			});

			if (!result.success) {
				throw new Error(`Finish exploring failed: ${result.error || 'Unknown error'}`);
			}

			if (result.data) {
				syncLearningMetadata(result.data);
			}
			// Fetch the authoritative shared status.
			// hasCompletedLearning will still be calculated for this specific user.
			await fetch_votes_and_confirms();
		} catch (error) {
			console.error('Error in complete_learning_phase:', error);
			errorMessage.set(`${error}`);
		} finally {
			isMarkingLearningComplete = false;
		}
	}

	async function warn_learning_time() {
		if (isWarningUsers) {
			return;
		}

		isWarningUsers = true;
		try {
			const result = await callGSCOREBandsAPI<typeof votes_and_confirms>('learning/warn', {
				group_session_id: data.groupSession.id,
				message: ownerWarningMessage.trim() || undefined
			});

			if (!result.success) {
				throw new Error(`Warn users failed: ${result.error || 'Unknown error'}`);
			}

			if (result.data) {
				syncLearningMetadata(result.data);
			}
			ownerWarningMessage = '';
		} catch (error) {
			console.error('Error in warn_learning_time:', error);
			errorMessage.set(`${error}`);
		} finally {
			isWarningUsers = false;
		}
	}

	async function advance_to_decision() {
		if (isAdvancingToDecision || !isOwner || !isConsensusPhase || !have_all_confirmed) {
			return;
		}

		isAdvancingToDecision = true;

		try {
			const result = await callGSCOREBandsAPI<{
				message: string;
			}>('consensus/advance', {
				group_session_id: data.groupSession.id
			});

			if (!result.success) {
				throw new Error(`Start decision phase failed: ${result.error || 'Unknown error'}`);
			}

			await fetch_score_bands();
			await fetch_votes_and_confirms(true);
		} catch (error) {
			console.error('Error advancing to decision phase:', error);
			errorMessage.set(`${error}`);
		} finally {
			isAdvancingToDecision = false;
		}
	}

	async function advance_to_consensus() {
		if (isAdvancingToConsensus) {
			return;
		}

		isAdvancingToConsensus = true;
		try {
			const result = await callGSCOREBandsAPI<typeof votes_and_confirms>('learning/advance', {
				group_session_id: data.groupSession.id
			});

			if (!result.success) {
				throw new Error(`Start consensus failed: ${result.error || 'Unknown error'}`);
			}

			if (result.data) {
				syncLearningMetadata(result.data);
			}
			await fetch_score_bands();
			await fetch_votes_and_confirms(true);
			//clusters_to_visible();
		} catch (error) {
			console.error('Error in advance_to_consensus:', error);
			errorMessage.set(`${error}`);
		} finally {
			isAdvancingToConsensus = false;
		}
	}

	/**
	 * Reverts group to specified iteration (owner only)
	 */
	async function revert_to(iteration: number) {
		try {
			const result = await callGSCOREBandsAPI<{ message: string }>('revert', {
				group_session_id: data.groupSession.id,
				group_iteration_id: iteration
			});

			if (result.success) {
				//console.log('Reverted to previous iteration successfully:', result.data?.message);
				// Refresh score bands and votes after reverting
				await fetch_score_bands();
				await fetch_votes_and_confirms();
				//clusters_to_visible();
			} else {
				throw new Error(`Revert iteration failed: ${result.error || 'Unknown error'}`);
			}
		} catch (error) {
			console.error('Error in revert_iteration:', error);
			errorMessage.set(`${error}`);
		}
	}

	/**
	 * Updates SCORE bands configuration and recalculates bands (owner only)
	 */
	async function configure(config: SCOREBandsGDMConfig) {
		try {
			const configureResult = await callGSCOREBandsAPI('configure', {
				// Group ID for which to apply the configuration
				group_session_id: data.groupSession.id,
				// Configuration object with all SCORE bands settings
				config: config
			});

			if (configureResult.success) {
				await fetch_score_bands();
				await fetch_votes_and_confirms(true);
				//clusters_to_visible();
			} else {
				throw new Error(`Configure failed: ${configureResult.error || 'Unknown error'}`);
			}
		} catch (error) {
			console.error('Error in configure:', error);
			errorMessage.set(`${error}`);
		}
	}

	async function restartScoreBands(targetPhase: RestartPhase) {
		//console.log('[restartScoreBands] called', targetPhase);

		if (!isOwner) {
			errorMessage.set('Only the group owner can reset the SCORE Bands process.');
			return;
		}

		if (isRestarting) {
			return;
		}

		const phaseLabel =
			targetPhase === 'learning'
				? 'Learning Phase'
				: targetPhase === 'consensus'
					? 'Consensus Phase'
					: 'Decision Phase';

		openConfirmDialog({
			title: `Reset to ${phaseLabel}?`,

			description:
				`Are you sure you want to reset the SCORE Bands process to the ${phaseLabel}? ` +
				'All progress after this point will be removed.',

			confirmText: 'Reset',
			cancelText: 'Cancel',

			confirmVariant: 'destructive',

			onConfirm: async () => {
				if (isRestarting) {
					return;
				}

				isRestarting = true;
				restartNotice = null;

				try {
					const payload = {
						group_session_id: data.groupSession.id,
						target_phase: targetPhase
					};

					//console.log('[restartScoreBands] sending:', payload);
					const restartResult = await callGSCOREBandsAPI<{
						message: string;
						group_session_id: number;
						head_iteration_id: number | null;
						phase: RestartPhase;
					}>('restart', payload);

					//console.log('[restartScoreBands] response:', restartResult);

					if (!restartResult.success) {
						throw new Error(restartResult.error ?? 'Failed to reset SCORE Bands.');
					}

					if (targetPhase === 'learning') {
						personalExplorationStack = [];

						learningState.selectedBand = null;

						learningState.savedBands = [];

						learningState.comparedBands = [];

						learningNotice = null;
					}

					selected_band = null;
					selected_solution = null;
					decisionNotice = null;
					vote_confirmed = false;
					cluster_visibility_map = {};

					await fetch_score_bands();

					await fetch_votes_and_confirms(true);

					//clusters_to_visible();
					//console.log('[restartScoreBands] completed successfully');

					restartNotice = `The SCORE Bands process was reset to the ${phaseLabel}.`;

					//console.log('[restartScoreBands] completed successfully');
				} catch (error) {
					console.error('[restartScoreBands] failed:', error);

					errorMessage.set(error instanceof Error ? error.message : String(error));
				} finally {
					isRestarting = false;
				}
			}
		});
	}
</script>

<svelte:head>
	<title>GDM-SCORE-bands | DESDEO</title>
	<meta name="description" content="Group decision making interface using Score-band method" />
</svelte:head>

<div class="flex min-w-0 flex-1 flex-col">
	{#if $errorMessage}
		<Alert title="Error" message={$errorMessage} variant="destructive" />
	{/if}

	{#if !data_loaded}
		<div class="flex h-96 items-center justify-center">
			<div class="text-center">
				<div class="loading loading-spinner loading-lg"></div>
				<p class="mt-4">Loading data...</p>
				{#if loading_error}
					<p class="text-error mt-2">Error: {loading_error}</p>
				{/if}
			</div>
		</div>
	{:else}
		{#if isLearningPhase && learningNotice}
			<div
				class="mb-4 rounded-xl border border-amber-200 bg-amber-50 px-4 py-3 text-sm text-amber-900"
			>
				{learningNotice}
			</div>
		{/if}
		<!-- Header and Instructions -->
		<div>
			<div class="mb-4 rounded-xl border border-blue-200 bg-blue-50 p-5">
				<div class="flex gap-4">
					<div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-blue-100">
						<Users class="h-6 w-6 text-blue-600" />
					</div>
					<div class="flex-1">
						<h2 class="text-md font-semibold text-slate-900">
							{phase === 'Learning Phase'
								? 'Learning Phase'
								: phase === 'Consensus Reaching Phase'
									? `Consensus Reaching Phase (Iteration ${latestIteration})`
									: phase === 'Decision Phase'
										? 'Decision Phase'
										: ''}
						</h2>
						<!-- Header Section -->
						{#if isDecisionMaker}
							<!-- Instructions Section -->
							{#if isLearningPhase}
								<p class="mt-2 text-sm text-slate-600">
									Explore the SCORE bands privately. Your selections and zoomed views do not affect
									the rest of the group. Mark yourself finished when you are done exploring.
								</p>
							{:else if isConsensusPhase && usersVote === null}
								<p class="mt-2 text-sm text-slate-600">
									Select one band that best matches your preferred objective ranges, then click
									Vote. Your vote helps the group narrow the solution space toward a shared region
									of interest. You can change your selection and vote again until you confirm your
									vote.
								</p>
							{:else if isDecisionPhase && usersVote === null && !isGroupDecisionReached}
								<div>Select the best solution from the solutions shown below and vote for it.</div>
							{/if}
							{#if isDecisionPhase && isGroupDecisionReached}
								<div>
									The group decision process is complete! The final solution selected is Solution {winnerSolutionIndex !==
									null
										? winnerSolutionIndex + 1
										: 'N/A'}.
								</div>
							{:else}
								{#if usersVote !== null && !have_all_voted}
									<div>
										You have voted for {isConsensusPhase ? 'band' : 'solution'}
										{isConsensusPhase ? usersVote : usersVote + 1}. You can still change your vote.
										To confirm your vote, please wait for other users to vote.
									</div>
									{#if isDecisionPhase && decisionNotice && !isGroupDecisionReached}
										<div class="mt-2 text-amber-700">
											{decisionNotice}
										</div>
									{/if}
								{/if}
								{#if usersVote !== null && have_all_voted && !vote_confirmed}
									<div>
										You have voted for {isConsensusPhase ? 'band' : 'solution'}
										{isConsensusPhase ? usersConsensusBandId : usersVote + 1}. You can still change
										your vote, or confirm your vote to proceed.
									</div>
								{/if}
								{#if usersVote !== null && vote_confirmed}
									<div>
										You have confirmed your vote for {isConsensusPhase ? 'band' : 'solution'}
										{isConsensusPhase ? usersVote : usersVote + 1}. Please wait for other users to
										confirm their votes.
									</div>
								{/if}
							{/if}
						{/if}
						{#if isOwner}
							<div class="mt-2 text-sm text-gray-600">
								{isLearningPhase
									? 'You can monitor who has finished exploring, and manually start the consensus phase once everyone is ready.'
									: 'You can revert to a previous iteration using the History Browser.'}
								<!-- {isConsensusPhase
									? 'You can also adjust the SCORE Bands parameters and recalculate the bands below.'
									: ''} -->
							</div>
						{/if}
					</div>
				</div>
			</div>
		</div>

		{#if isLearningPhase}
			<div class="grid grid-cols-1 gap-4 xl:grid-cols-[280px_minmax(0,1fr)_340px]">
				<ScoreBandsLeftSidebar
					phase="learning"
					{isOwner}
					{isDecisionMaker}
					problemName={data.problem.name ?? 'Current problem'}
					{learningTimeLabel}
					clusterIds={SCOREBands.clusterIds}
					clusterColors={cluster_colors}
					clusterVisibilityMap={cluster_visibility_map}
					onVisibilityChange={setClusterVisibility}
					showBands={show_bands}
					showMedians={show_medians}
					canToggleBands={canToggleBands()}
					canToggleMedians={canToggleMedians()}
					onShowBandsChange={setShowBands}
					onShowMediansChange={setShowMedians}
					currentConfig={scoreBandsResult?.options ?? null}
					{latestIteration}
					{totalVoters}
					onRecalculate={configure}
					{history}
					currentIterationId={groupIterationId}
					onRevertToIteration={revert_to}
					onRestartToPhase={restartScoreBands}
					{canRestartToPhase}
					{isRestarting}
				/>

				<main class="space-y-4">
					<div class="bg-card rounded-lg border shadow-sm">
						<div class="flex items-center justify-between border-b px-4 py-3">
							<div>
								{#if personalExplorationStack.length > 0}
									{@const currentExploration =
										personalExplorationStack[personalExplorationStack.length - 1]}

									<h2 class="text-sm font-semibold">Personal exploration</h2>

									<p
										class="
					text-muted-foreground mt-1
					text-xs
				"
									>
										Exploring inside band
										{currentExploration.parentClusterId}. This view is private.
									</p>
								{:else}
									<h2 class="text-sm font-semibold">Explore the solution space</h2>

									<p
										class="
					text-muted-foreground mt-1
					text-xs
				"
									>
										Your exploration is private and does not affect the group.
									</p>
								{/if}
							</div>
						</div>

						<div class="h-[520px] p-4">
							<ScoreBands
								data={SCOREBands.data}
								axisNames={SCOREBands.axisNames}
								axisPositions={SCOREBands.axisPositions}
								axisSigns={SCOREBands.axisSigns}
								axisDirections={SCOREBands.axisDirections}
								axisUnits={SCOREBands.axisUnits}
								groups={SCOREBands.clusterIds}
								{options}
								bands={SCOREBands.bands}
								medians={SCOREBands.medians}
								scales={SCOREBands.scales}
								clusterVisibility={cluster_visibility_map}
								clusterColors={cluster_colors}
								axisOptions={axis_options}
								axisOrder={effective_axis_order}
								axisDescriptions={SCOREBands.axisDescriptions}
								onBandSelect={selectLearningBand}
								onAxisSelect={handle_axis_select}
								selectedBand={learningState.selectedBand}
								selectedAxis={selected_axis}
							/>
						</div>
					</div>

					<ClusterBandTable
						axisNames={SCOREBands.axisNames}
						axisDirections={SCOREBands.axisDirections}
						axisUnits={SCOREBands.axisUnits}
						axisDescriptions={SCOREBands.axisDescriptions}
						bands={clusterBandRows}
						selectedBand={learningState.selectedBand}
						onBandSelect={selectLearningBand}
					/>
				</main>

				<ScoreBandsRightSidebar
					phase="learning"
					{isOwner}
					{isDecisionMaker}
					learning={{
						totalVoters,
						learningCompletedCount,
						hasCompletedLearning,
						allDecisionMakersFinishedLearning,

						isMarkingLearningComplete,
						isWarningUsers,
						isAdvancingToConsensus,

						ownerWarningMessage,

						selectedLearningBand: learningState.selectedBand,

						selectedBandSolutionCount,
						requiredClusterCount,
						cannotZoomIntoSelectedBand,

						savedBands: learningState.savedBands,

						solutionsPerCluster: SCOREBands.solutions_per_cluster,

						isExploringBand,

						explorationDepth: personalExplorationStack.length,

						onOwnerWarningMessageChange: setOwnerWarningMessage,

						onFinishExploring: complete_learning_phase,

						onSaveBand: toggleSavedBand,

						onRemoveSavedBand: toggleSavedBand,

						onExploreBand: exploreLearningBand,

						onBackOneLevel: backOneExplorationLevel,

						onExitExploration: exitPersonalExploration,

						onWarnUsers: warn_learning_time,

						onAdvanceToConsensus: advance_to_consensus
					}}
				/>
			</div>
		{:else if isConsensusPhase}
			<div class="grid grid-cols-1 gap-4 xl:grid-cols-[300px_minmax(0,1fr)_360px]">
				<!-- LEFT: Data & Settings -->
				<ScoreBandsLeftSidebar
					phase="consensus"
					{isOwner}
					{isDecisionMaker}
					problemName={data.problem.name ?? 'Current problem'}
					clusterIds={SCOREBands.clusterIds}
					clusterColors={cluster_colors}
					clusterVisibilityMap={cluster_visibility_map}
					onVisibilityChange={setClusterVisibility}
					showBands={show_bands}
					showMedians={show_medians}
					canToggleBands={canToggleBands()}
					canToggleMedians={canToggleMedians()}
					onShowBandsChange={setShowBands}
					onShowMediansChange={setShowMedians}
					currentConfig={scoreBandsResult?.options ?? null}
					{latestIteration}
					{totalVoters}
					onRecalculate={configure}
					{history}
					currentIterationId={groupIterationId}
					onRevertToIteration={revert_to}
					onRestartToPhase={restartScoreBands}
					{canRestartToPhase}
					{isRestarting}
				/>

				<!-- CENTER: Visualization + band table -->
				<main class="space-y-4">
					<div class="bg-card rounded-lg border shadow-sm">
						<div class="flex items-center justify-between border-b px-4 py-3">
							<div>
								<h2 class="text-sm font-semibold">Visualization</h2>
								<p class="text-muted-foreground mt-1 text-xs">
									Select a band in the chart or in the table below.
								</p>
							</div>
						</div>

						<div class="h-[520px] p-4">
							<ScoreBands
								data={SCOREBands.data}
								axisNames={SCOREBands.axisNames}
								axisPositions={SCOREBands.axisPositions}
								axisSigns={SCOREBands.axisSigns}
								axisDirections={SCOREBands.axisDirections}
								axisUnits={SCOREBands.axisUnits}
								axisDescriptions={SCOREBands.axisDescriptions}
								groups={SCOREBands.clusterIds}
								{options}
								bands={SCOREBands.bands}
								medians={SCOREBands.medians}
								scales={SCOREBands.scales}
								clusterVisibility={cluster_visibility_map}
								clusterColors={cluster_colors}
								axisOptions={axis_options}
								axisOrder={effective_axis_order}
								onBandSelect={handle_band_select}
								onAxisSelect={handle_axis_select}
								selectedBand={selected_band}
								selectedAxis={selected_axis}
							/>
						</div>

						<div class="text-muted-foreground border-t px-4 py-3 text-sm">
							{#if isDecisionMaker}
								{#if have_all_voted}
									<div class="flex flex-wrap items-center gap-x-6 gap-y-2 px-4 py-3 text-xs">
										<span class="text-muted-foreground font-medium"> Axis colors: </span>

										<span class="flex items-center gap-2">
											<span class="h-3 w-3 rounded-full bg-green-600"></span>
											<span>Green — Agreement</span>
										</span>

										<span class="flex items-center gap-2">
											<span class="h-3 w-3 rounded-full bg-red-600"></span>
											<span>Red — Disagreement</span>
										</span>

										<span class="flex items-center gap-2">
											<span class="h-3 w-3 rounded-full bg-slate-400"></span>
											<span>Default — Neutral</span>
										</span>
									</div>
								{:else}
									Each band represents a group of possible solutions. As voting progresses, the
									group narrows down which solutions remain available.
								{/if}
							{:else}
								Each band represents a group of possible solutions. As voting progresses, the group
								narrows down which solutions remain available.
							{/if}
						</div>
					</div>

					<ClusterBandTable
						axisNames={SCOREBands.axisNames}
						bands={clusterBandRows}
						axisDirections={SCOREBands.axisDirections}
						axisUnits={SCOREBands.axisUnits}
						axisDescriptions={SCOREBands.axisDescriptions}
						selectedBand={selected_band}
						onBandSelect={handle_band_select}
					/>
				</main>

				<!-- RIGHT: Voting + consensus -->
				<ScoreBandsRightSidebar
					phase="consensus"
					{isOwner}
					{isDecisionMaker}
					consensus={{
						totalVoters,
						clusterIds: SCOREBands.clusterIds,
						clusterColors: cluster_colors,
						selectedBand: selected_band,
						userVotedBand: usersConsensusBandId,
						voteConfirmed: vote_confirmed,
						haveAllVoted: have_all_voted,
						haveAllConfirmed: have_all_confirmed,
						isConsensusVoteSyncing,
						isContinuingConsensus: isContinuingConsensus,
						isAdvancingToDecision: isAdvancingToDecision,
						axisNames: SCOREBands.axisNames,
						axisAgreement: axis_agreement,
						voters: voterStatuses,
						getClusterVoteCount,
						getClusterVotePercent,
						getConsensusLabel,
						getConsensusClasses,
						onBandSelect: handle_band_select,
						onVote: voteForSelectedBand,
						onConfirmVote: confirm_vote,
						onContinueConsensus: continue_consensus,
						onAdvanceToDecision: advance_to_decision,
						minimumVotes: selectedMinimumVotes,
						savedMinimumVotes: minimumVotes,
						maximumBandVotes,
						isUpdatingMinimumVotes,
						onMinimumVotesChange: (value: number) => {
							selectedMinimumVotes = value;
						},
						onUpdateMinimumVotes: updateMinimumVotes
					}}
				/>
			</div>
		{:else if isDecisionPhase}
			<div class="grid grid-cols-1 gap-4 xl:grid-cols-[300px_minmax(0,1fr)_360px]">
				<!-- LEFT: Data & History -->
				<ScoreBandsLeftSidebar
					phase="decision"
					{isOwner}
					{isDecisionMaker}
					problemName={data.problem.name ?? 'Current problem'}
					clusterIds={[]}
					clusterColors={{}}
					clusterVisibilityMap={{}}
					onVisibilityChange={() => {}}
					showBands={false}
					showMedians={false}
					canToggleBands={false}
					canToggleMedians={false}
					onShowBandsChange={() => {}}
					onShowMediansChange={() => {}}
					currentConfig={null}
					latestIteration={null}
					{totalVoters}
					onRecalculate={configure}
					{history}
					currentIterationId={groupIterationId}
					onRevertToIteration={revert_to}
					onRestartToPhase={restartScoreBands}
					{canRestartToPhase}
					{isRestarting}
				/>

				<!-- CENTER: PCP + numerical values -->
				<main class="space-y-4">
					<div class="bg-card rounded-lg border shadow-sm">
						<div class="flex items-center justify-between border-b px-4 py-3">
							<div>
								<h2 class="text-sm font-semibold">Solution comparison</h2>

								<p class="text-muted-foreground mt-1 text-xs">
									Select a solution in the parallel coordinates plot or in the table below.
								</p>
							</div>
						</div>

						<div class="h-[520px] p-4">
							{#if decisionResult && decisionSolutions.length > 0}
								<ParallelCoordinates
									data={decisionSolutions}
									dimensions={decisionObjectiveDimensions}
									selectedIndex={selected_solution}
									onLineSelect={handle_solution_select}
									referenceData={{
										preferredSolutions:
											usersVote !== null
												? [
														{
															values: decisionSolutions[usersVote],
															label: `Your Vote: Solution ${usersVote + 1}`
														}
													]
												: []
									}}
								/>
							{:else}
								<div
									class="
								text-muted-foreground
								flex h-full items-center
								justify-center text-sm
							"
								>
									Loading solutions...
								</div>
							{/if}
						</div>

						<div class="text-muted-foreground border-t px-4 py-3 text-sm">
							The lines represent the candidate solutions retained for the final group decision.
						</div>
					</div>

					{#if decisionResult && decisionSolutions.length > 0}
						<div class="bg-card rounded-lg border shadow-sm">
							<div class="border-b px-4 py-3">
								<h2 class="text-sm font-semibold">Numerical values</h2>

								<p class="text-muted-foreground mt-1 text-xs">
									Compare objective values or select a solution from the table.
								</p>
							</div>

							<div class="p-4">
								<ScoreBandsSolutionTable
									problem={data.problem}
									solutions={decisionSolutions}
									dimensions={decisionObjectiveDimensions}
									selectedSolution={selected_solution}
									onSolutionSelect={handle_solution_select}
									userVotedSolution={usersVote}
									groupVotes={votes_and_confirms.votes || {}}
								/>
							</div>
						</div>
					{/if}
				</main>

				<!-- RIGHT: Solution voting -->
				<ScoreBandsRightSidebar
					phase="decision"
					{isOwner}
					{isDecisionMaker}
					decision={{
						totalVoters,
						selectedSolution: selected_solution,
						userVote: usersVote,
						voteConfirmed: vote_confirmed,
						haveAllVoted: have_all_voted,
						haveAllConfirmed: have_all_confirmed,
						isGroupDecisionReached,
						winnerSolutionIndex,
						decisionNotice,
						voters: voterStatuses,
						onVote: () => vote(selected_solution),
						onConfirmVote: confirm_vote,
						onSolutionSelect: handle_solution_select
					}}
				/>
			</div>
		{:else}
			<!-- FALLBACK: Unknown phase -->
			<div class="alert alert-error">
				<span>Unknown phase: {phase}</span>
			</div>
		{/if}
	{/if}
</div>

<style>
	:global(.container) {
		max-width: 100%;
	}
</style>
