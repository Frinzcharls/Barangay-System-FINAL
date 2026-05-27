# TODO - Fix Age Group Filter Overlap Bug

## Step 1: Identify affected UI
- [x] Located clustering filters in `client/src/pages/ClusteringInsights.tsx`

## Step 2: Implement UI layout fix
- [x] Refactor filter toolbar container from responsive grid to flexbox (wrap on mobile)
- [x] Add spacing (`gap-*`) and alignment (`items-end`)
- [x] Prevent dropdown clipping by ensuring parent overflow is visible and stacking is correct


## Step 3: Verify
- [x] Build completed successfully (Vite client + server)
- [ ] Manually verify: Age Group dropdown opens without overlapping/cutting cluster cards
- [ ] Verify responsive: desktop single row, mobile wraps/stack cleanly


