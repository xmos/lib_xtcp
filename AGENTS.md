# XMOS Library Agent Guidance

Before making changes, read the repository-specific guidance below and the
[XMOS agent instructions](https://github.com/xmos/xskills/blob/main/AGENTS.md).
Follow the central instructions to identify and consult relevant xskills guidance.

If central guidance is inaccessible, use this repository's README and relevant
documentation, preserve existing APIs and compatibility requirements, and report
the access limitation and any material verification gaps.

## Repository-Specific Guidance

- Read [Events and Connections](doc/rst/lib_xtcp.rst#events-and-connections)
  before integrating `xtcp_if`. Check the API and backend source at the revision
  the application uses; older connection and send examples may have different
  behaviour.
- Start from the `examples/app_simple_echo` tasks for the selected transport.
  Keep the XC interface and event handling in XC when adapting portable C code.
- Verify socket changes with two concurrent sockets so the test does not depend
  on the first socket ID. Test connected and unconnected UDP separately when
  both modes are used. For TCP, include a peer that sends data and then closes.
