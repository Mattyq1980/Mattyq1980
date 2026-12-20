[← Matthew’s portfolio](../README.md)　 /　 Applied AI

# MOTHER

**Local AI assistant · Python, SQLite and llama.cpp**

When an assistant says it has found a problem, I want to know what evidence would change its mind. MOTHER is a persistent assistant. In a separate research build I tested whether it could make a prediction, inspect a measurement and revise its own explanation.

![A model makes a measurable prediction. A bounded instrument returns an observation. The model compares it with its prediction and a researcher checks the proposed fix.](../images/research.png)

## A growing result

In one experiment, a result grew each time it was read. The model predicted that the growth would be in the audit field. A controlled measurement separated that field from the event data.

| Field | Before | After |
| --- | ---: | ---: |
| Audit | 43 characters | 43 characters |
| Events | 153 characters | 16,343 characters |

The model withdrew its prediction and identified that earlier results were appearing inside later events. It also got the subtraction wrong. The increase was **16,190 characters**. Keeping the measurements separate made both findings visible.

## Why the proposed fix stayed in the lab

The proposed change fixed an empty page but skipped an eligible record on a populated page. In another run, the model continued defending its explanation after repeated identical outcomes.

The December 2026 experiment showed partial self-correction with outside help. A researcher selected the problem, supplied the measuring instrument and initiated the trial. The live assistant did not receive the experimental change. The result leaves an open question about when an assistant would choose to challenge its own answer.

[Next · Mallowville and temporary visitors →](mallowville.md)
