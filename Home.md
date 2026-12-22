# CeraFlaw wiki

CeraFlaw is AI visual inspection for ceramic tiles. A camera or a phone photo goes to a
Python backend, a YOLO model finds **edge chipping**, **surface defects** and
**line/cracks**, and every inspection gets a **PASS**, **REVIEW** or **FAIL** verdict
that can be traced to a batch, shift, operator and model. A Flutter app (macOS,
Windows, Linux, iOS, Android, Web) runs inspections, handoffs and history.

- Website: <https://sithumraigamage.github.io/CeraFlaw-Website/> (source:
  [CeraFlaw-Website](https://github.com/SithumRaigamage/CeraFlaw-Website), with its own
  [wiki](https://github.com/SithumRaigamage/CeraFlaw-Website/wiki))
- Code and the full documentation: [CeraFlaw repository](https://github.com/SithumRaigamage/CeraFlaw)

## Pages

| Page | What it covers |
|---|---|
| [[Status Report]] | Where the project stands today: what is done, what is open, what's next |
| [[Getting Started]] | Run the backend and the app on your machine |
| [[Architecture]] | How the pieces fit, and the decision records |
| [[Features]] | What the product does today, screen by screen |
| [[Development Workflow]] | Branches, checks, pull requests and releases |
| [[Roadmap and Backlog]] | Sprints, the 2.0 backlog and what comes next |
| [[Documentation Index]] | Where each detailed document lives in the repository |

The wiki is a map. The documents in the repository's `docs/` folder are the source of
truth and change with the code in the same pull request.
