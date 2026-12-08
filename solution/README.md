# Solution source

**Status: not included.** The agent was built in Copilot Studio and its design, configuration, and test results are documented in `docs/`. The Dataverse solution export isn't in this repo because the Power Platform environment it was built in is no longer accessible. Rebuilding the agent in a work-style environment and exporting it would fill this folder.

Unpacked source of the `ITHelpdeskCopilot` Dataverse solution goes here when it is exported.

```bash
pac auth create --environment https://<your-env>.crm.dynamics.com
pac solution export --name ITHelpdeskCopilot --path ./out/ITHelpdeskCopilot.zip
pac solution unpack --zipfile ./out/ITHelpdeskCopilot.zip --folder ./solution/ITHelpdeskCopilot --packagetype Unmanaged
```

Never commit the exported `.zip` or any credentials.
