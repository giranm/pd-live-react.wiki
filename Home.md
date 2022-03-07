# UPDATE: THIS WIKI IS DEPRECATED (7th March 2022)

This wiki is now deprecated in favour of GitHub projects, which allow better tracking of roadmap items.  
Please use https://github.com/users/giranm/projects/1/views/1

***

# PagerDuty Live
This repository hosts the source code for PagerDuty Live, an open-source, single page application which enables organisations to manage their PagerDuty incidents in real-time through a unified console view.

> Application URL: https://giranm.github.io/pd-live-react/

<kbd>
<img width="1625" alt="Screenshot 2021-11-05 at 18 35 16" src="https://user-images.githubusercontent.com/20474443/140561598-d771ea60-157c-4fc6-aaa7-af31765f955f.png">
</kbd>

## Roadmap

### Alpha (Q4 2021)

##### Functionality

- [x] OAuth2 login
- [x] `react-table` implementation: multisort, customizable columns, selectable rows, custom cell renderers, etc.
- [x] `react-window` implementation for infinite scrolling (highly performant for large incident set)
- [x] Global search with `Fuse.js` against incident data
- [x] Query filters to limit incident data in view
- [x] Manage Incidents: Acknowledge, Escalate, Reassign, Add Responders, Update Priority, Snooze, Merge, and Resolve.
- [x] Run actions, including Custom Incident Actions, Webhooks, and Response Plays
- [x] Local session storage using `redux-persist`

##### Code

- [x] Disclaimer modal to indicate this is NOT an officially supported product (i.e. use at your own risk)
- [x] Linting + Formatting (via `prettier-eslint`)
- [x] PagerDuty Themeing
- [x] Tests (including suitable framework)
- [x] Environment variable overrides
- [x] CI/CD pipeline (GitHub Actions)
- [x] Deployment/Bundling Steps (GitHub Pages)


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
- [x] Local cache clearing/purging does not clear out `state.incidentTable`
- [x] Resizing column will toggle on sort for that column (unintended)
- [x] Multi-region OAuth not supported, which causes infinite loops in login


### Beta (H1 2023)
- [ ] Add prop-types (type checking) to components
- [ ] Incident Details Modal (e.g. alerts, related incidents, etc)
- [ ] Dark Mode via Theme Provider
- [ ] i18n Support
- [ ] Status / Stakeholder Updates
- [ ] Rundeck Actions
- [ ] Markdown Notes
- [ ] Animated Rows (e.g. render updates)
- [ ] Save and load pre-configured settings (e.g. bounce local cache to disk or remote storage)