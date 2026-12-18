# Sceneplane MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-davad00-sceneplane-mcp-74d3194c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-davad00-sceneplane-mcp-74d3194c)

Give your AI agent cloud Blender. Build, inspect, render, animate, and export editable 3D scenes through a remote MCP connection.

**[Make your first 3D asset free — no credit card](https://sceneplane.online/launch?utm_source=github&utm_medium=repository&utm_campaign=first_project&utm_content=readme).** Free includes 30 compute minutes per month. Blender runs in the cloud; your agent runs in the client you choose.

[Share your first render or ask a setup question in the welcome thread](https://github.com/davad00/sceneplane-mcp/discussions/1).

## Actual Sceneplane examples

[Open the December gallery and ELARA film](https://github.com/davad00/sceneplane-mcp/releases/tag/gallery-20261208) for seven editable Blender scenes and a 30-second look inside the orrery.

### ELARA No.4 brass orrery

![Painted planets on slender brass arms above a stack of exposed gears. A hand crank extends over the calendar dial.](assets/elara-no4.png)

Look beneath the planets to see how the layers of the gear train fit around the central shaft.

[Explore ELARA No.4 in 3D](https://sceneplane.online/viewer?m=elara-no4-launch) · [Editable Blender file](https://sceneplane.online/gallery-assets/elara-no4-launch-20261207.blend?dl=1) · [GLB](https://sceneplane.online/gallery-assets/elara-no4-launch-20261207.glb?dl=1)

### HALCYON 30 valve amplifier

![A wood-sided amplifier with glass valves and two analog meters. Its wire cage sits beside the chassis.](assets/halcyon-30.png)

With the cage off, you can look through the glass valves and see the filaments and plates inside.

[Explore HALCYON 30 in 3D](https://sceneplane.online/viewer?m=halcyon-30-launch) · [Editable Blender file](https://sceneplane.online/gallery-assets/halcyon-30-launch-20261207.blend?dl=1) · [GLB](https://sceneplane.online/gallery-assets/halcyon-30-launch-20261207.glb?dl=1)

### VESPER No.7

![VESPER No.7: dark green portable typewriter with round keys, ribbon spools, a typed sheet, and its removed service panel.](assets/vesper-no7.png)

[Explore VESPER No.7 in 3D](https://sceneplane.online/viewer?m=vesper-no7-launch) · [Editable Blender file](https://sceneplane.online/gallery-assets/vesper-no7-launch-20260924.blend?dl=1) · [GLB](https://sceneplane.online/gallery-assets/vesper-no7-launch-20260924.glb?dl=1)

This is a detailed visual assembly, not a claim of a functional or print-ready typewriter.

### AUREL 35 cinema projector

![AUREL 35 cinema projector with twin film reels, exposed gears, a detailed lens, and a removed service panel.](assets/aurel35.png)

[Explore the projector in 3D](https://sceneplane.online/viewer?m=aurel35-launch) · [Watch its assembly and exploded-view presentation](https://bsky.app/profile/sceneplane.bsky.social/post/3mwbprz44h22m) · [Editable Blender file](https://sceneplane.online/gallery-assets/aurel35-launch-20260924.blend?dl=1)

The film is a staged animation of the model, not a recording of its original modeling process. These examples involved iteration; a single prompt does not guarantee the same result.

## Connect your agent

1. Create your free account at [Sceneplane](https://sceneplane.online/launch?utm_source=github&utm_medium=repository&utm_campaign=first_project&utm_content=setup).
2. In the dashboard, choose **Connect agent**, select your client, and follow its install or sign-in action. Cursor and VS Code have install links; other clients use their supported connector flow or a short command.

Remote endpoint: **`https://mcp.sceneplane.online/v1`**

Transport: **Streamable HTTP**

Authentication: **OAuth browser sign-in**, or a dashboard API key for clients that support authorization headers.

### Claude Code

```sh
claude mcp add --transport http sceneplane https://mcp.sceneplane.online/v1
```

Run `/mcp` in Claude Code, select Sceneplane, and sign in.

### Codex CLI

```sh
codex mcp add sceneplane --url https://mcp.sceneplane.online/v1
codex mcp login sceneplane
```

### Cline

Use the [Cline installation guide](llms-install.md). Cline's remote JSON transport is `streamableHttp`; authentication belongs in private client settings. The guide includes a read-only connection check before starting a compute job.

### Other MCP clients

Add a remote HTTP server with the endpoint above and choose OAuth. The included [`.mcp.json`](.mcp.json) contains the connection definition for clients that accept that format. Client support, plan requirements, and administrator settings vary; use the dashboard's client-specific instructions.

Never put an API key in a public repository. Clients without OAuth can use an API key through their own secure settings.

## Your first result

Start with a small scene so you can check the workflow before spending your compute budget:

> Use Sceneplane to create my first project: a small ceramic planter with a rounded rim on a simple studio floor. Check my available budget, build the scene, render a 512×512 preview within my free limits, wait for the completed result, and give me the download link. Do not use paid external generation services.

Inspect the preview, ask for one specific change at a time, and export the `.blend` if you want to continue editing in Blender. GLB is useful for web viewers. STL exports need geometry validation before printing. Rendering and exports run as cloud jobs; wait for completion before treating a download as ready.

Your AI client may have its own subscription or model costs. Sceneplane's free compute allowance does not include those external costs.

## First 100 promotion

Through **December 31, 2026 UTC**, the first **100 eligible Free account owners** who exhaust all 30 compute minutes in one UTC calendar month receive **one calendar month of beta free** automatically, while places remain.

Beta free includes 4 compute hours per UTC month, 2 concurrent workers per deployment, 2 deployments, up to 2048×2048 rendering with 256 samples, and 10 GiB storage. Existing monthly usage counts toward the 4-hour allowance. Free resumes afterward with no automatic charge. The campaign expires at **January 1, 2027, 00:00 UTC**.

[Current availability and full terms](https://sceneplane.online/launch?utm_source=github&utm_medium=repository&utm_campaign=first_project&utm_content=promo)

## Links and scope

- [Documentation](https://sceneplane.online/docs)
- [Pricing and limits](https://sceneplane.online/pricing)
- [Smithery listing](https://smithery.ai/servers/sceneplane/sceneplane)
- [Official MCP Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/online.sceneplane%2Fsceneplane/versions/1.2.0)
- [X](https://x.com/ScenePlane) · [Bluesky](https://bsky.app/profile/sceneplane.bsky.social)
- Support: support@sceneplane.online

This repository contains public connection instructions and showcase assets. It does not contain the hosted platform implementation. The connection wrapper and documentation use the [MIT license](LICENSE); that license does not grant rights to the proprietary hosted platform. Showcase images remain copyright Sceneplane and are not included in the MIT license.
