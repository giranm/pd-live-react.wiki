# PagerDuty Live
This repository hosts the source code for PagerDuty Live, a single page application which enables organisations to manage their PagerDuty incidents in real-time through a unified console view.

<img width="1623" alt="Screenshot 2021-11-04 at 14 46 53" src="https://user-images.githubusercontent.com/20474443/140336293-32b06e7b-c375-4783-aac1-062b08bfe39a.png">

## Roadmap

### Alpha (Q4 2021)

##### Functionality

- [x] OAuth2 Login
- [x] Escalate Incident
- [x] Reassign Incident
- [x] Add Responders to Incident
- [x] Update Priority of Incident
- [x] Custom snooze duration for Incident
- [x] Merge Incidents
- [x] Run Action (including Custom Incident Actions, Webhooks, and Response Plays)
- [x] Implement `react-table` (e.g. multisort, resizeable columns, selectable rows, etc)
- [x] Global Search against incident data
- [x] Formatting of cells (e.g. locale date format, status, etc)
- [x] Add loading modal when fetching data from `/incidents` endpoint
- [x] Infinite scrolling using `react-window`
- [x] Store settings using session data: Global search, query settings, and table settings.

##### Code

- [x] Linting + Formatting (via `prettier-eslint`)
- [x] PagerDuty Themeing
- [ ] Tests (including suitable framework)
- [ ] Deployment/Bundling Steps

##### Bugs (Known)

- [x] Minor display bugs (incident resolution and creation duplication)
- [x] Slow query performance for large number of incidents (due to 100 results limit on API)
- [x] 429 (rate throttling) issues when requests notes for each incident (from large incident query above)
- [x] Empty Incident component rendered before table (for non-empty incidents list)
- [x] "Fetching notes" displayed when new incidents are added to the table (i.e. notes have not been fetched)
- [x] Selected incidents which disappear post-action keeps state (e.g. enablePostActions remains true)
- [x] External system sync (post-action) button (e.g. disabled correctly, but enabled on incident reselect due to incident store not refreshed)
- [x] Resolved incidents still appear in the table after a period (most likely memoization of react-table) (think this is resolved with fixing log entries clearing)
- [x] Updating column order reverts to width defined under `src/util/incident-table-column.js`
- [ ] Updating columns may occasionally reset back to `minWidth`
- [x] `state.querySettings.incidentPriority` resets on render, thereby losing persisted data
- [ ] `react-select` within query settings does not render existing selections when not in view (needs re-rendering via hook)
- [ ] Local cache clearing/purging does not clear out `state.incidentTable`


### Beta (H1 2023)
- [ ] Dark Mode via Theme Provider
- [ ] i18n Support
- [ ] Status / Stakeholder Updates
- [ ] Rundeck Actions
- [ ] Markdown Notes
- [ ] Save and load pre-configured settings