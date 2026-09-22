# Separate Repos Approach

This approach uses **three separate repositories**:

1. **shared-types** - npm package with TypeScript types
2. **backend** - Fastify API (Lambda-deployable)
3. **frontend** - Next.js app

## Structure

```
separate-repos/
├── shared-types/   # → github.com/cortexair/fullstack-shared-types
│                   #   Published as @cortexair/fullstack-types on npm
├── backend/        # → github.com/cortexair/fullstack-backend
│                   #   Depends on @cortexair/fullstack-types
└── frontend/       # → github.com/cortexair/fullstack-frontend
                    #   Depends on @cortexair/fullstack-types
```

## Workflow

### Changing Types

1. Make changes in `shared-types`
2. Bump version, publish to npm
3. Update dependency in `backend` and `frontend`
4. Fix any type errors
5. Deploy both apps

### Adding Features

1. Define types in `shared-types` (if new)
2. Implement in `backend`
3. Implement in `frontend`
4. Each can be deployed independently

## Pros

- **Clear boundaries** - Each repo has single responsibility
- **Independent deploys** - Can deploy BE without FE and vice versa
- **Team autonomy** - Different teams can own different repos
- **Versioned types** - Explicit versioning of the type contract

## Cons

- **Type sync friction** - Manual process to update types
- **Multiple repos** - More repos to manage
- **Coordination** - Breaking type changes need careful rollout
- **CI/CD complexity** - Need to manage multiple pipelines

## When to Use

- Large teams with clear FE/BE split
- When you need independent deployment cycles
- When different teams own different parts
- Enterprise environments with strict repo policies
