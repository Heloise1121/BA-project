# Person2Patient — Strategic Growth & Capacity Planner

Johns Hopkins Carey Business School | Business Analytics project prototype

## Purpose
Optimize founder time across five activities, subject to service capacity, delegation review time and minimum activity requirements. Compare hiring, workload and conversion scenarios.

## Run locally
Open `index.html` in a browser. Keep all five website files in the same directory. No server or dependencies are required.

## Deploy with GitHub Pages
1. Create a GitHub repository named `person2patient-growth-planner`.
2. After obtaining permission to publish interview data, upload the contents of this directory to the repository root (not the enclosing folder).
3. Commit to `main`. Open Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Use the URL displayed in Pages settings once deployment completes.

## Files
- index.html: interface and methodology
- style.css: project visual identity and responsive layout
- assumptions.js: default inputs and activity definitions
- optimizer.js: integer-hour optimization engine
- app.js: input handling, results and scenario rendering

## Model and evidence
Interview estimates and derived values are distinguished from illustrative assumptions in the interface. The sales funnel accounts for outreach and meeting time, contribution margin and client lifetime. The model enumerates delegation and sales hours and allocates remaining hours by marginal return. It uses a simplified steady-state service capacity constraint. Estimated net value is not accounting profit. Non-sales return coefficients and diminishing returns are unvalidated. No secondary research benchmarks have been verified. New hires are modeled as service staff. Brand styling is a project concept, not official company identity.

## Publication and validation
Obtain company permission before public deployment: interview-derived revenue, client counts, conversion rates and staffing are embedded in the source. A public repository exposes these values. Do not upload confidential or patient information. Validate assumptions and browser interactions before final submission. This project is not an official company product.
