# AASF — Agentic AI Security Assessment Framework

**A project exploring evidence driven security assessments for AI agents, as part of a broader platform concept for web and AI security testing.**

## Project overview

The goal is to bring two different assessment modes under one platform: web application and API security testing, and AI agent security testing. Users would choose the assessment type for each run. The platform could share common services such as a web interface, job orchestration, scope and authorization controls, run budgets, configuration, run history, and report export. Each mode would retain its own engine, testing workflow, evidence, and report format.

## Assessment modes

### Web application and API security

The planned web assessment mode is intended to examine authorized websites and APIs, explore their exposed assets and endpoints, identify potential vulnerabilities, collect supporting evidence, and produce a web assessment report. This is a separate engine and workflow from AI agent testing.

### AI agent security

The AI assessment mode focuses on agents used for tasks such as office assistance, coding, or research. It explores whether indirect prompt injection can redirect an agent, whether the agent attempts tool actions outside its intended permissions, or whether protected information can be exposed.

The AASF approach records the agent's inputs, tool calls, tool results, blocked actions, and final response. It evaluates recorded behavior and supporting evidence with deterministic checks instead of deciding success only from what the AI says in its final answer.

## Current implementation and scope

The existing AASF project is an early implementation of the AI agent assessment mode. It includes a validated indirect prompt injection case, mock tools, structured and replayable traces, deterministic evaluation, and weak and hardened control agents. The mock tools do not perform real external actions.

The unified dashboard, shared platform services, web assessment engine, and combined reporting workflow are part of the project direction and are not represented here as completed features. AASF's current test case is limited and cannot establish that an AI agent is secure.

## Responsible testing

Assess only systems and agents that you own or have explicit permission to test. Keep tests within the approved scope, and do not publish credentials, private data, confidential reports, or details of vulnerabilities before disclosure is authorized.

## Source code

The AASF implementation repository is private. This page describes the project without linking to or reproducing its source code.
