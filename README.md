# Web Monitor

A modern Python implementation inspired by the monitoring system I developed for my 2004 master's thesis at the University of Illinois Urbana-Champaign.

The application combines a Flask web interface, a website monitoring engine, historical state and change analysis, ActivityInfo persistence and reporting, and automated monitoring on Google Cloud.

**[Live application](https://web-monitor-510601.ew.r.appspot.com/)**

## Run locally

Requires Python 3.11 or newer. See [prerequisites](docs/prerequisite.md) for ActivityInfo setup and secrets.

```sh
git clone https://github.com/sobulo/web-monitor.git
cd web-monitor
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
python main.py
```

Open <http://127.0.0.1:8080/>. Run the test suite with `python -m pytest`.

## Run on App Engine

See [prerequisites](docs/prerequisite.md) before deploying.

```sh
gcloud config get-value project
gcloud app deploy app.yaml
```

The production app runs on App Engine Standard, with Cloud Scheduler invoking the daily monitoring endpoint.

## Development and verification

The project was developed incrementally, with verification checkpoints covering the monitoring engine, persistence, historical queries, web interface, reporting and production deployment.

The offline test suite contained 269 passing tests at the production deployment acceptance gate. Additional verification included live ActivityInfo integration, known-value reporting checks and scheduled production execution.

The development process was also an exercise in AI-assisted software engineering, combining rapid implementation with technical review, automated testing, verification of generated output and explicit acceptance criteria.

## Documentation

- [Architecture](docs/architecture.md) - System design, technical decisions and integration boundaries.
- [Staged execution](docs/staged-execution.md) - Implementation stages and verification checkpoints.
- [Reporting acceptance](docs/reporting-acceptance.md) - Reporting validation using controlled test data.
- [Prerequisites](docs/prerequisite.md) - Configuration and deployment requirements.
- [Technical discussions](docs/discussions/) - Condensed records of design discussions, decisions and technical reviews.

## Notes

- The original 2004 Perl monitoring implementation is preserved in this [historical repository](https://github.com/sobulo/sobulo-web-monitor-2004).
- Both repositories are collaborative technical endeavors between Segun Sobulo, ChatGPT and Codex. My involvement included directing the development process, evaluating technical decisions, reviewing generated output and verifying implementation behavior.
- Technology selection, integration and deployment decisions were informed by the capabilities and recommended practices documented in the [Google Cloud technical documentation](https://cloud.google.com/docs) and the [ActivityInfo API documentation](https://www.activityinfo.org/support/docs/api/).
