# Azure CI/CD — React + Python → Azure Web Apps

Complete Azure DevOps pipeline: React frontend + Python backend, built & tested in parallel, deployed to Azure Web App **staging slots**, then swapped to production with **zero downtime**.

🎥 Full walkthrough video: **Data Depth** on YouTube — "Azure CI/CD Pipeline: React + Python on Azure Web Apps (Full Setup)"

## What's here
- [`azure-pipelines.yml`](azure-pipelines.yml) — the entire pipeline, commented

## Quick start
1. Repo layout: `/frontend` (React) + `/backend` (Python with `requirements.txt`)
2. Create 2 Azure Web Apps (Node 20 + Python 3.12 Linux), each with a `staging` slot
3. ADO → Project Settings → Service connections → new **Azure Resource Manager** connection using **workload identity federation**, scoped to your resource group
4. Update the 3 variables at the top of the YAML (service connection + app names)
5. Pipelines → New pipeline → point it at this YAML → run
6. ADO → Environments → `production` → add an **Approval** check

## The gotchas (save yourself a week)
- React tests hang in CI → run with `--watchAll=false`
- Python app 502s after "successful" deploy → fix the gunicorn `startUpCommand`
- Oryx rebuilding your zip → app setting `SCM_DO_BUILD_DURING_DEPLOYMENT=false`
- Monorepo rebuilding everything → path filters in `trigger.paths`
