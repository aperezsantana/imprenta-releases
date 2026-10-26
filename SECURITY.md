# Security

## Reporting a vulnerability

Report it privately through GitHub, on the public downloads repository:
**[Report a vulnerability](../../security/advisories/new)**
(the Security tab → Advisories → *Report a vulnerability*). The report is visible
only to the maintainer until an advisory is published, and it needs no email
address from either of us. Please include:

- what you found and why it matters
- the steps or code needed to reproduce it
- the Imprenta version, macOS version, and Mac model you saw it on

Please do not open a public issue for a vulnerability. Expect an
acknowledgement within a week. If you have not heard back after that, comment on
your own advisory — a missed notification is far more likely than a decision to
ignore you.

There is no bug bounty.

## Supported versions

Only the most recent release gets security fixes. Older versions are not
patched; upgrade instead.

## Scope: what Imprenta deliberately exposes

Imprenta's whole job is to put a printer on the local network. Sharing a
printer starts a listener on this Mac, bound to the primary network interface,
and advertises it over Bonjour as an AirPrint service. That listener speaks
IPP over HTTP and **has no authentication**, because AirPrint clients do not
offer any.

That means: **anyone who can reach that port on your network can print to that
printer.** This is by design. It is the same exposure a real network printer
has, and it is what makes the print sheet on an iPhone work without a login
prompt.

Job visibility is deliberately narrower than printing. A client can only list,
inspect, and cancel jobs that it submitted through Imprenta itself: the proxy
tracks the jobs it created and refuses to report or cancel anything else. Jobs
you printed locally on this Mac are never exposed over the network, and the
job owner Imprenta reports is a fixed placeholder rather than your login name.

The consequences follow from that:

- Imprenta is for trusted home and office networks. Do not share a printer
  onto a network you would not hand a physical printer to — open guest Wi-Fi,
  a coworking LAN, a conference network.
- Printers are only shared while the app is running. Quitting Imprenta takes
  them off the network.
- Print jobs travel unencrypted, as IPP over plain HTTP. Anyone able to
  observe the traffic between the client and this Mac can read the document.
- A submitted job is handed to the local CUPS queue and prints under the
  account running Imprenta.

Reports that amount to "an unauthenticated device on the LAN can print" are
describing the product, not a vulnerability. What *is* in scope:

- reaching anything other than the shared print queues through the listener —
  path traversal, arbitrary file read or write, command execution
- crashing or hanging the app with a malformed IPP or HTTP request
- escaping the queue allowlist: submitting to, inspecting, or cancelling jobs
  on a CUPS queue the user did not share
- the listener binding somewhere broader than intended, or staying bound after
  the printer is unshared or the app quits
- anything that leaks the contents of `~/Library/Application Support/Imprenta`
  off the machine

The app runs unsandboxed and shells out to `lpstat`, `ipptool`, `lp` and
`cancel`, because sharing a CUPS queue needs them. Argument-injection paths
into those tools are in scope.
