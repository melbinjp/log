---
title: When an MCP result loses its error flag
description: A missing error flag made an unknown tool result look successful. The rigout repair rejects that result and shows what arrived.
date: 2026-11-22
slug: mcp-missing-error-flag
---
A tool call can fail. Its wrapper can still report success. In rigout, one cause was a result without a recognised error flag.

[rigout](https://github.com/melbinjp/rigout) gives authorised AI agents access to a machine through MCP.
It supports command execution, processes and files. A false success result can send the next step in the wrong direction.

The defect was in the result adapter. MCP used `isError` in one supported version and `is_error` in another.
The adapter checked both names and returned `None` when neither existed. Python converts `None` to `False`, so the wrapper treated an unknown result as success.

The [merged repair](https://github.com/melbinjp/rigout/pull/66) gives an absent field its own value.
The adapter reads either known field, and when both are absent it raises `UnknownResultShapeError` with a preview of the result.

A field explicitly set to `None` stays distinct from an absent field.
Existing formats keep working.

The [implementation](https://github.com/melbinjp/rigout/blob/6bc40fc/src/rigout/results.py) and
[regression tests](https://github.com/melbinjp/rigout/blob/6bc40fc/tests/unit/test_result_shape.py) cover both field names, true and false values, an explicit `None`, and an object with neither field.

Ask one question: what happens when the response changes shape?
Test it directly. A familiar success response cannot prove how an unfamiliar one behaves.

This repair shipped in [rigout 0.4.1 on PyPI](https://pypi.org/project/rigout/0.4.1/).
