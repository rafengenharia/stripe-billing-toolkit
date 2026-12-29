# Pre-code - written before the code

Slice: <name it here>

## 1. Data contract

- In (endpoint, port, payload):
- Out (response, event, stored row):
- Fields and their meaning:
- A missing value stays missing; never a zero where the source said nothing:

## 2. States

- Loading / in flight:
- Empty result:
- Error (each one the caller can provoke, with the status it gets):
- Full (the happy path, with the fields a person reads):

## 3. Which test proves each rule

- "<rule>" - `TestName`

## 4. What done looks like

- In one sentence a person could check:
