# metric-name-shape

People naming a Prometheus-style metric.

The name is lowercase with underscores.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/metric-name-shape
```

Manual:

```bash
cp -r skills/metric-name-shape ~/.claude/skills/metric-name-shape
```

## Command

```bash
python skills/metric-name-shape/scripts/check.py check skills/metric-name-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
