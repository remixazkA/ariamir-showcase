# Ariamir Server

**Windows pilot · Reviewed 31 December 2026** · [Desktop tour](whats-new-2026-12.md) · [Project status](current-status.md)

A workplace with one capable computer and several modest laptops has two different needs. Sometimes everyone wants to use the same model with their own chats. Sometimes colleagues also need to continue the same project. Ariamir Server offers a mode for each.

| | Inference | Organization |
| --- | --- | --- |
| What the administrator shares | Selected model profiles | Model profiles and selected projects |
| Where to continue a conversation | The original personal workspace or browser | An authorized workstation with access to the project |
| Document access | No shared project library in this mode | Versioned text documents and selected project memory |
| Who decides access | The administrator grants a workstation access to profiles | The administrator also grants project access to people or groups |

<p align="center">
  <a href="../media/screenshots/2026-12/server-setup.png"><img src="../media/screenshots/2026-12/server-setup.png" alt="Server setup offering inference or organization mode. The one-time code field is empty." width="58%"></a>
</p>

*Setup in Spanish. The organization and administrator names are examples. The five vertices mark the server application.*

## Inference

An administrator publishes a model profile on a central computer. A user links a workstation with an invitation, selects the profile and sends a request. The server receives the prompt and the material sent for inference. Personal history staying on the workstation does not mean the request stays there.

The desktop can switch back to its own model. A server profile is a separate choice from an external cloud provider.

[![Server overview with the CPU profile online and the queue empty](../media/screenshots/2026-12/server-overview.png)](../media/screenshots/2026-12/server-overview.png)

*The overview shows the model, its device and available slots. This example comes from an organization server, which also provides inference.*

## Organization

A project has its own conversations, documents and access rules. In the example below, the administrator gave a group edit access to the fictional Fiscal project. The effective permissions view shows who inherited that access.

[![Project administration with a group, an example member and the resulting edit permission](../media/screenshots/2026-12/server-access.png)](../media/screenshots/2026-12/server-access.png)

## Check a revision

In a local trial, a fictional budget changed from €820 to €830. The first workstation attached revision 2 and asked for the total. Qwen 3.5 2B running on CPU returned €830. The interface still asked the reader to check the figure.

[![The server workspace showing revision 2 of the budget and an answer of €830 with a verification reminder](../media/screenshots/2026-12/server-budget.png)](../media/screenshots/2026-12/server-budget.png)

A second authorized browser session reopened the chat, followed the attachment to revision 2 and inspected the earlier €820 text in revision 1. A separate account without access could not see the project. After the administrator revoked access, the linked session returned to the pairing screen.

<p align="center">
  <a href="../media/screenshots/2026-12/server-narrow.png"><img src="../media/screenshots/2026-12/server-narrow.png" alt="The same budget conversation in a narrow browser viewport with the navigation collapsed" width="245"></a>
</p>

*The same conversation at a narrow browser width. This capture shows responsive layout only.*

## What the pilot establishes

The exercise used isolated browser profiles on **one Windows computer** with synthetic data. It covered a model response, document history, project visibility and revocation. A separate desktop trial used the [shared project window](whats-new-2026-12.md#open-a-shared-project).

Testing across physical workstations with trusted HTTPS, concurrent demand and recovery during extended use remains open. The desktop project pilot covers text documents. Its scope excludes Office and PDF imports, desktop automation on shared records and local model execution over those records.

[Return to the showcase](../README.md) · [Public disclosure policy](public-disclosure-policy.md)
