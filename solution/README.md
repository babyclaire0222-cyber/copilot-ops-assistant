# Solution source

Unpacked source of the `ITHelpdeskCopilot` Dataverse solution goes here.

```bash
pac auth create --environment https://<your-env>.crm.dynamics.com
pac solution export --name ITHelpdeskCopilot --path ./out/ITHelpdeskCopilot.zip
pac solution unpack --zipfile ./out/ITHelpdeskCopilot.zip --folder ./solution/ITHelpdeskCopilot --packagetype Unmanaged
```

Never commit the exported `.zip` or any credentials.
