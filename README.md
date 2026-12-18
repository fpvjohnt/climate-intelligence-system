# Climate data briefing

Eight Python scripts collect indicators covering temperature, emissions and air quality, sea level, extreme weather, energy, Arctic conditions, US climate and global climate. The [summary script](agents/summary_agent.py) launches each collector and combines its printed results into a terminal report.

## Run locally

From the repository root in a Python virtual environment, install the dependencies.

```sh
python -m pip install requests python-dotenv
```

Copy [config/.env.example](config/.env.example) to `config/.env` and supply your own credentials for the sources you use. The local file is ignored by Git. Keep the example blank.

```sh
python main.py
python agents/temperature_agent.py
python agents/summary_agent.py
```

The first command checks configuration. The second isolates one data source. The third runs the full collection. Availability depends on upstream services. The summary collects standard output, so check an individual script directly if its section is empty.

## Implementation

- [Temperature collector](agents/temperature_agent.py) shows the request and parsing logic.
- [Energy transition collector](agents/energy_transition_agent.py) covers energy indicators.
- [Summary runner](agents/summary_agent.py) groups the output by topic.

This prototype assembles a fixed-format briefing. It does not use a language model to interpret the observations.
