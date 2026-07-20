# Sentinel AI Architecture

## Architectural Goals

The architecture should be:

- Modular
- Extensible
- Model-provider independent
- Easy to test
- Production-ready
- Open-source friendly

---

## High Level Architecture

             User

              |

              v

      Sentinel CLI/API

              |

              v

    Evaluation Orchestrator

              |

  +-----------+-----------+

  |                       |

  v                       v
(OpenAI, Claude)      (DeepEval)
  |                       |

  +-----------+-----------+

              |

              v

      Reporting Engine

              |

              v

       Release Decision

---

## Core Components

## 1. Evaluation Engine

Responsible for:

- Running evaluation metrics
- Comparing outputs
- Calculating scores

Should not know:

- Where prompts come from
- Which model provider is used

---

## 2. Model Provider Layer

Responsible for:

- Communicating with LLM providers
- Standardizing model responses

Supported providers may include:

- OpenAI
- Anthropic
- Local models

The system should allow adding providers without changing core logic.

---

## 3. Dataset Management

Responsible for:

- Loading evaluation datasets
- Managing test cases
- Versioning datasets

---

## 4. Release Gate

Responsible for:

- Applying quality thresholds
- Making pass/fail decisions
- Producing release recommendations

---

## 5. Reporting Engine

Responsible for:

- Generating evaluation reports
- Showing metrics
- Providing explanations

---

## Design Principles

## Separation of concerns

Each component owns one responsibility.

## Provider independence

Business logic must not depend on specific AI vendors.

## Configuration driven

Behavior should be controlled through configuration.

## Testability

Every component should be independently testable.

---

## When Uncertain

### Evidence-Based Decisions

AI must not infer architecture from folder names alone.

Before making architectural claims:

1. Verify the information exists in project documentation.
2. Reference the exact source document.
3. If the information is not documented, ask for clarification.

Folder names do not define architecture.
Documentation defines architecture.

## Future Extensions

The architecture should support:

- AI QA Copilot
- Agent workflows
- Browser automation
- RAG evaluation
- Continuous monitoring
