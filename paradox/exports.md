# Public API

## assertGraphPersistenceOperation

Kind: `function`
Module: `src/features/graph/domain/assertGraphPersistenceOperation.ts`
Source: `src/features/graph/domain/assertGraphPersistenceOperation.ts:6:1`

Reject persistence operations that violate the portable graph storage contract.

### Signatures

- `(operation: unknown)`
  - operation: `unknown`
  - returns: `void`

## assertGraphStorageData

Kind: `function`
Module: `src/features/graph/domain/assertGraphStorageData.ts`
Source: `src/features/graph/domain/assertGraphStorageData.ts:4:1`

Reject storage data that cannot round-trip through the portable persistence profile.

### Signatures

- `(data: unknown)`
  - data: `unknown`
  - returns: `void`

## createGraph

Kind: `function`
Module: `src/features/graph/domain/createGraph.ts`
Source: `src/features/graph/domain/createGraph.ts:5:1`

Create a deterministic graph and reject ambiguous or dangling identities.

### Signatures

- `(input: Graph<NodeData, EdgeData, NodeId, EdgeId>) => Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - input: `Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - returns: `Graph<NodeData, EdgeData, NodeId, EdgeId>`

## filterGraph

Kind: `function`
Module: `src/features/graph/domain/filterGraph.ts`
Source: `src/features/graph/domain/filterGraph.ts:5:1`

Project a graph by node and edge predicates while removing dangling edges.

### Signatures

- `(graph: Graph<NodeData, EdgeData, NodeId, EdgeId>, options: { readonly node?: (node: GraphNode<NodeData, NodeId>) => boolean; readonly edge?: (edge: GraphEdge<EdgeData, NodeId, EdgeId>) => boolean; }) => Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - graph: `Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - options: `{ readonly node?: (node: GraphNode<NodeData, NodeId>) => boolean; readonly edge?: (edge: GraphEdge<EdgeData, NodeId, EdgeId>) => boolean; }`
  - returns: `Graph<NodeData, EdgeData, NodeId, EdgeId>`

## findCyclePath

Kind: `function`
Module: `src/features/graph/domain/findCyclePath.ts`
Source: `src/features/graph/domain/findCyclePath.ts:5:1`

Return one closed cycle path, optionally restricted to a subset of graph nodes.

### Signatures

- `(graph: Graph<NodeData, EdgeData, NodeId, EdgeId>, nodeIds?: readonly NodeId[] | undefined) => readonly NodeId[] | null`
  - graph: `Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - nodeIds: `readonly NodeId[] | undefined` (optional)
  - returns: `readonly NodeId[] | null`

## findCyclicComponents

Kind: `function`
Module: `src/features/graph/domain/findCyclicComponents.ts`
Source: `src/features/graph/domain/findCyclicComponents.ts:5:1`

Return strongly connected components that represent graph cycles.

### Signatures

- `(graph: Graph<NodeData, EdgeData, NodeId, EdgeId>) => readonly (readonly NodeId[])[]`
  - graph: `Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - returns: `readonly (readonly NodeId[])[]`

## findStronglyConnectedComponents

Kind: `function`
Module: `src/features/graph/domain/findStronglyConnectedComponents.ts`
Source: `src/features/graph/domain/findStronglyConnectedComponents.ts:6:1`

Return strongly connected components in deterministic node order.

### Signatures

- `(graph: Graph<NodeData, EdgeData, NodeId, EdgeId>) => readonly (readonly NodeId[])[]`
  - graph: `Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - returns: `readonly (readonly NodeId[])[]`

## getReachableNodeIds

Kind: `function`
Module: `src/features/graph/domain/getReachableNodeIds.ts`
Source: `src/features/graph/domain/getReachableNodeIds.ts:5:1`

Return deterministic reachable node IDs from one graph node.

### Signatures

- `(graph: Graph<NodeData, EdgeData, NodeId, EdgeId>, startId: NodeId, options?: { readonly direction?: "incoming" | "outgoing"; readonly includeStart?: boolean; }) => readonly NodeId[]`
  - graph: `Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - options: `{ readonly direction?: "incoming" | "outgoing"; readonly includeStart?: boolean; }` (optional)
  - startId: `NodeId`
  - returns: `readonly NodeId[]`

## Graph

Kind: `type`
Module: `src/types/graph.ts`
Source: `src/types/graph.ts:21:1`

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| edges | property | `readonly GraphEdge<EdgeData, NodeId, EdgeId>[]` | yes |  |
| nodes | property | `readonly GraphNode<NodeData, NodeId>[]` | yes |  |

## GraphEdge

Kind: `type`
Module: `src/types/graph.ts`
Source: `src/types/graph.ts:9:1`

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| data | property | `EdgeData` | yes |  |
| id | property | `EdgeId` | yes |  |
| source | property | `NodeId` | yes |  |
| target | property | `NodeId` | yes |  |
| type | property | `string` | no |  |

## GraphId

Kind: `unknown`
Module: `src/types/graph.ts`
Source: `src/types/graph.ts:1:1`

## GraphJsonObject

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:10:1`

A JSON object that preserves named structured graph data without encoding collisions.

## GraphJsonValue

Kind: `unknown`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:7:1`

A lossless JSON-compatible value for optional structured graph data.

## GraphNode

Kind: `type`
Module: `src/types/graph.ts`
Source: `src/types/graph.ts:3:1`

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| data | property | `NodeData` | yes |  |
| id | property | `NodeId` | yes |  |
| labels | property | `readonly string[]` | no |  |

## GraphPersistenceCapability

Kind: `unknown`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:37:1`

An operation capability that a persistence session may expose.

## GraphPersistenceConformanceCase

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:166:1`

One provider-neutral behavior that every persistence adapter must prove. These are executable
adapter-test requirements, not behavior exercised by this provider-neutral package itself.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| id | property | `"stable-edge-identity" \| "atomic-rollback" \| "node-delete-safety" \| "idempotent-mutation-count" \| "traversal-inclusion-and-order" \| "cursor-consistency"` | yes |  |
| requirement | property | `string` | yes |  |

## graphPersistenceConformanceCases

Kind: `value`
Module: `src/features/graph/domain/graphPersistenceConformanceCases.ts`
Source: `src/features/graph/domain/graphPersistenceConformanceCases.ts:4:14`

The small provider-neutral behavioral contract for every graph persistence adapter.

| id | requirement |
| --- | --- |
| stable-edge-identity | An existing edge upsert rejects changed source, target, or type. |
| atomic-rollback | A failed mutate operation leaves every node and edge unchanged. |
| node-delete-safety | Deleting a node with attached edges fails unless the same batch deletes those edges. |
| idempotent-mutation-count | Replaying an unchanged mutation succeeds and reports zero state-changing mutations. |
| traversal-inclusion-and-order | Traversal pages return unique stable-ID-ordered edges and every referenced endpoint node. |
| cursor-consistency | Every traversal page declares whether its cursor is snapshot-consistent or live. |

## GraphPersistenceLoadSnapshotOperation

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:47:1`

Restore one complete immutable graph revision by its stable key.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| kind | property | `"loadSnapshot"` | yes |  |
| revision | property | `string` | yes |  |

## GraphPersistenceMutation

Kind: `unknown`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:53:1`

One change within an atomic graph mutation.

## GraphPersistenceMutationOperation

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:64:1`

An all-or-nothing ordered sequence of graph mutations. Upserts are idempotent; an edge upsert
must not silently change an existing edge's endpoints or type. Deleting a node with attached
edges must fail unless those edges are deleted by the same batch.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| kind | property | `"mutate"` | yes |  |
| mutations | property | `readonly GraphPersistenceMutation[]` | yes |  |

## GraphPersistenceMutationResult

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:102:1`

The receipt for a committed atomic mutation. `mutationCount` is the number of individual
mutations that changed persisted state; replaying an already-applied mutation therefore counts
as zero.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| kind | property | `"mutated"` | yes |  |
| mutationCount | property | `number` | yes |  |

## GraphPersistenceNodesOperation

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:70:1`

A direct lookup of durable graph nodes by their stable identifiers.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| kind | property | `"nodes"` | yes |  |
| nodeIds | property | `readonly string[]` | yes |  |

## GraphPersistenceNodesResult

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:108:1`

The result of a direct node lookup; unknown identifiers are omitted.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| kind | property | `"nodes"` | yes |  |
| nodes | property | `readonly StoredGraphNode[]` | yes |  |

## GraphPersistenceOperation

Kind: `unknown`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:90:1`

One provider-neutral persistence operation.

## GraphPersistencePort

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:158:1`

The provider-neutral boundary that opens durable graph persistence sessions.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| openAsync | method | `() => Promise<GraphPersistenceSession>` | yes |  |

## GraphPersistenceResult

Kind: `unknown`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:139:1`

The result of executing a provider-neutral persistence operation.

## GraphPersistenceSession

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:151:1`

A live persistence session with explicit capability discovery and lifecycle. Implementations
must commit every `mutate` batch atomically or roll it back entirely; `unsupported` cannot
represent a partial commit.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| capabilities | property | `readonly GraphPersistenceCapability[]` | yes |  |
| closeAsync | method | `() => Promise<void>` | yes |  |
| executeAsync | method | `(operation: GraphPersistenceOperation) => Promise<GraphPersistenceResult>` | yes |  |

## GraphPersistenceSnapshotResult

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:114:1`

The result of restoring one immutable graph revision, or no result when it is absent.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| graph | property | `StoredGraph` | no |  |
| kind | property | `"snapshot"` | yes |  |

## GraphPersistenceStoreSnapshotOperation

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:40:1`

An immutable, complete graph revision identified by a caller-owned stable key.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| graph | property | `StoredGraph` | yes |  |
| kind | property | `"storeSnapshot"` | yes |  |
| revision | property | `string` | yes |  |

## graphPersistenceTraversalLimits

Kind: `value`
Module: `src/features/graph/constants/persistence.ts`
Source: `src/features/graph/constants/persistence.ts:2:14`

Portable traversal limits that providers must enforce before issuing graph queries.

## GraphPersistenceTraversalOperation

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:79:1`

A bounded graph traversal request with an opaque provider cursor.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| cursor | property | `string` | no |  |
| direction | property | `GraphTraversalDirection` | yes |  |
| kind | property | `"traverse"` | yes |  |
| maxDepth | property | `number` | yes |  |
| pageSize | property | `number` | yes |  |
| startNodeIds | property | `readonly string[]` | yes |  |
| types | property | `readonly string[]` | no |  |

## GraphPersistenceTraversalResult

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:124:1`

One deterministic bounded traversal page. Edges must be unique and ordered by stable edge ID;
included nodes must cover their endpoints. `cursorConsistency` makes the provider's page-to-page
consistency boundary explicit.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| cursorConsistency | property | `"snapshot" \| "live"` | yes |  |
| edges | property | `readonly StoredGraphEdge[]` | yes |  |
| kind | property | `"traversal"` | yes |  |
| nextCursor | property | `string` | no |  |
| nodes | property | `readonly StoredGraphNode[]` | yes |  |

## GraphPersistenceUnsupportedResult

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:133:1`

The explicit response for an operation whose session capability is genuinely unavailable.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| capability | property | `GraphPersistenceCapability` | yes |  |
| kind | property | `"unsupported"` | yes |  |

## GraphScalar

Kind: `unknown`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:4:1`

A scalar that can be stored and compared natively by a graph provider.

## GraphStorageData

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:15:1`

Native filterable properties and optional structured document data for one stored element.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| document | property | `GraphJsonObject` | no |  |
| properties | property | `Readonly<Record<string, GraphScalar>>` | yes |  |

## GraphTraversalDirection

Kind: `unknown`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:76:1`

The direction in which a graph traversal expands paths.

## reverseGraph

Kind: `function`
Module: `src/features/graph/domain/reverseGraph.ts`
Source: `src/features/graph/domain/reverseGraph.ts:5:1`

Reverse every directed edge while preserving identities and metadata.

### Signatures

- `(graph: Graph<NodeData, EdgeData, NodeId, EdgeId>) => Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - graph: `Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - returns: `Graph<NodeData, EdgeData, NodeId, EdgeId>`

## StoredGraph

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:31:1`

A persisted graph snapshot represented through the canonical graph model.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| edges | property | `readonly StoredGraphEdge[]` | yes |  |
| nodes | property | `readonly StoredGraphNode[]` | yes |  |

## StoredGraphEdge

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:26:1`

A durable directed relationship with a non-empty type.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| data | property | `import("./persistence").GraphStorageData` | yes |  |
| id | property | `string` | yes |  |
| source | property | `string` | yes |  |
| target | property | `string` | yes |  |
| type | property | `string` | yes |  |

## StoredGraphNode

Kind: `type`
Module: `src/types/persistence.ts`
Source: `src/types/persistence.ts:21:1`

A durable graph node with a non-empty label set.

### Members

| Name | Kind | Type | Required | Description |
| --- | --- | --- | --- | --- |
| data | property | `import("./persistence").GraphStorageData` | yes |  |
| id | property | `string` | yes |  |
| labels | property | `readonly [string, ...string[]]` | yes |  |

## topologicalSort

Kind: `function`
Module: `src/features/graph/domain/topologicalSort.ts`
Source: `src/features/graph/domain/topologicalSort.ts:5:1`

Return a deterministic topological node order, or null when the graph is cyclic.

### Signatures

- `(graph: Graph<NodeData, EdgeData, NodeId, EdgeId>) => readonly NodeId[] | null`
  - graph: `Graph<NodeData, EdgeData, NodeId, EdgeId>`
  - returns: `readonly NodeId[] | null`
