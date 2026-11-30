# Architect the bot someone will actually pay for

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

**Scenario**  
You've learned RAG, LangChain, LangGraph, and n8n. Now it's time to apply everything you've learned to design a real-world autonomous agent. You're an AI consultant tasked with scoping a project for a client. You need to select the right technologies, define the scope, assess risks, and create a project plan. This lab focuses on planning and design - the critical first step before building.

**Learning Objectives**
- [ ] Apply technology selection framework to choose the right tools for a use case
- [ ] Scope an AI agent project from idea to MVP
- [ ] Assess risks and define mitigation strategies
- [ ] Create a comprehensive project plan
- [ ] (Optional) Build a minimal prototype to validate feasibility

**Estimated Time:** 60-90 minutes (planning), +30-60 minutes (optional implementation)

**Prerequisites:**
- [ ] Understanding of RAG concepts and implementation
- [ ] Familiarity with LangChain and LangGraph
- [ ] Experience with n8n workflows
- [ ] Basic project planning skills
- [ ] Understanding of AI agent architectures

---

## Core path

1. Complete **Part 1: Planning (Required)**.
2. Complete **1. Use Case**.
3. Complete **2. Technology Stack**.
4. Complete **3. MVP Scope**.
5. Complete **4. Risk Assessment**.
6. Complete **5. Implementation Plan**.
7. Complete **6. Success Metrics**.

> **Work requirement:** The tips provide guidance and partial templates. They do not provide the complete solution. You must do the work, run the checks, and explain your own result.

## Introduction

Building an autonomous agent isn't just about coding, it's also about making the right decisions:
- **What problem are we solving?** (Use case selection)
- **Which technologies fit?** (RAG? LangChain? LangGraph? n8n?)
- **What's the minimum viable product?** (Scope definition)
- **What could go wrong?** (Risk assessment)
- **How do we build it?** (Implementation plan)

**This lab teaches you:**
- How to systematically evaluate use cases for AI agents
- How to select the right technology stack
- How to scope projects from idea to MVP
- How to identify and mitigate risks
- How to create actionable project plans

**Why this matters:**
- Real-world projects require careful planning before coding
- Technology selection impacts cost, complexity, and success
- Proper scoping prevents project overruns
- Risk assessment helps avoid common pitfalls
- Planning saves time and money in the long run

**Success criteria:**
- [ ] Selected a clear use case for an autonomous agent
- [ ] Applied technology selection framework
- [ ] Defined MVP scope with clear boundaries
- [ ] Identified key risks and mitigation strategies
- [ ] Created comprehensive project plan document
- [ ] (Optional) Built minimal prototype demonstrating feasibility

---

## Reference Materials

**Documentation:**
- [LangChain Documentation](https://docs.langchain.com/)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [n8n Documentation](https://docs.n8n.io/)
- [RAG Best Practices](https://www.pinecone.io/learn/retrieval-augmented-generation/)

**Project Planning:**
- Review: the **Review and Project Preparation** lesson
- Technology selection framework from module-3 lessons

---

## Step-by-Step Instructions

### Part 1: Planning (Required)

#### Step 1: Select a Use Case

**Objective:** Choose a real-world problem that an autonomous agent could solve. Tip: if you have a hard time getting started, ask an LLM to choose one for you.

**What to do:**
1. **Review use case options** (or propose your own):

**Option A: Customer Support Agent**
- Automatically answer customer questions using company knowledge base
- Escalate complex issues to human agents
- Track conversation history and satisfaction

**Option B: Research Assistant**
- Automatically research topics and compile summaries
- Answer questions based on multiple sources
- Track research history and sources

**Option C: Document Q&A System**
- Answer questions about internal company documents
- Support multiple document types (PDFs, Word, web pages)
- Provide citations and source tracking

**Option D: Lead Qualification Agent**
- Qualify leads from website forms or emails
- Ask follow-up questions to understand needs
- Route qualified leads to appropriate sales team

**Option E: Your Own Idea**
- Propose a use case relevant to your interests or work
- Ensure it requires autonomous agent capabilities (not just simple automation)

2. **Select one use case** and document:
   - **Problem statement:** What problem does this solve?
   - **Target users:** Who will use this agent?
   - **Success criteria:** How do we know it's working?
   - **Current process:** How is this done manually today?

---

#### Step 2: Apply Technology Selection Framework

**Objective:** Determine which technologies are needed for your use case.

**What to do:**
1. **Answer these questions for your use case:**

**Does it need external knowledge?**
- [ ] Yes → Needs RAG
- [ ] No → Can use LLM knowledge only

**Does it need to interact with external systems?**
- [ ] Yes → Needs tools/integrations (LangChain tools or n8n)
- [ ] No → Can be standalone

**Does it need multi-step reasoning?**
- [ ] Yes → Consider LangGraph for structured workflows
- [ ] No → Simple LangChain agent might suffice

**Does it need to integrate with business systems?**
- [ ] Yes → n8n for orchestration and integrations
- [ ] No → Can be standalone Python application

**Does it need to be autonomous (run without human input)?**
- [ ] Yes → Needs scheduling, error handling, monitoring
- [ ] No → Can be on-demand only

2. **Document your technology stack:**
   - **Core LLM:** (OpenAI, Anthropic, etc.)
   - **RAG components:** (Vector DB, embeddings, chunking strategy)
   - **Agent framework:** (LangChain, LangGraph, or custom)
   - **Orchestration:** (n8n, custom scheduler, or none)
   - **Tools/integrations:** (What external systems does it need?)

3. **Justify your choices:**
   - Why did you choose these technologies?
   - What alternatives did you consider?
   - What are the trade-offs?

---

#### Step 3: Define MVP Scope

**Objective:** Define the minimum viable product - the smallest version that delivers value.

**What to do:**
1. **List all possible features** for your agent (brainstorm everything)

2. **Categorize features:**
   - **Must-have (MVP):** Core functionality that solves the main problem
   - **Should-have (v2):** Important but not critical for first version
   - **Nice-to-have (v3+):** Enhancements for future versions

3. **Define MVP boundaries:**
   - **What's included:** List all MVP features
   - **What's excluded:** List what's explicitly out of scope
   - **Success metrics:** How will you measure MVP success?

**Example MVP scope:**
<details>
<summary>Show code for this step (code)</summary>

```
MVP Features:
- Answer questions from knowledge base (RAG)
- Support PDF documents only
- Single language (English)
- Basic conversation memory
- Simple web interface

Out of Scope (v2+):
- Multi-language support
- Multiple document types
- Advanced analytics
- Mobile app
- Integration with CRM
```

</details>

---

#### Step 4: Assess Risks and Mitigation

**Objective:** Identify potential problems and plan how to address them.

**What to do:**
1. **Identify risks** in these categories:

**Technical Risks:**
- API rate limits or costs
- Model accuracy/hallucination
- Integration failures
- Performance issues

**Business Risks:**
- User adoption
- Change management
- Cost overruns
- Scope creep

**Data Risks:**
- Data quality
- Privacy/security
- Data availability
- Bias in training data

2. **For each risk, document:**
   - **Risk description:** What could go wrong?
   - **Probability:** High, Medium, Low
   - **Impact:** High, Medium, Low
   - **Mitigation strategy:** How will you prevent or handle it?

**Example risk assessment:**
<details>
<summary>Show code for this step (code)</summary>

```
Risk: High API costs from excessive LLM calls
Probability: Medium
Impact: High
Mitigation: 
- Implement caching for common queries
- Use cheaper models for simple tasks
- Set up cost monitoring and alerts
- Optimize prompts to reduce token usage
```

</details>

---

#### Step 5: Create Project Plan

**Objective:** Document your complete project plan.

**What to do:**
1. **Create a project plan document** with these sections:

**Project Overview:**
- Use case description
- Target users
- Success criteria

**Technology Stack:**
- Selected technologies
- Justification for choices
- Alternatives considered

**MVP Scope:**
- Included features
- Excluded features
- Success metrics

**Risk Assessment:**
- Identified risks
- Mitigation strategies

**Implementation Phases:**
- Phase 1: Setup and data preparation
- Phase 2: Core agent development
- Phase 3: Integration and testing
- Phase 4: Deployment and monitoring

**Timeline:**
- Estimated time for each phase
- Key milestones
- Dependencies

**Resources Needed:**
- Team members and roles
- Tools and services
- Budget considerations

2. **Use this template structure:**

<details>
<summary>Show code for this step (markdown)</summary>

```markdown
# Autonomous Agent Project Plan

## 1. Use Case
[Describe your selected use case]

## 2. Technology Stack
[Document your technology choices and justifications]

## 3. MVP Scope
[Define what's in and out of scope]

## 4. Risk Assessment
[Identify risks and mitigation strategies]

## 5. Implementation Plan
[Break down into phases with timeline]

## 6. Success Metrics
[How will you measure success?]
```

</details>

---

### Part 2: Optional Simple Implementation

#### Step 6: Build Minimal Prototype

**Objective:** Create a simple prototype to validate your plan.

**What to do:**
1. **Choose the simplest possible implementation** of your MVP:
   - Use the most basic version of each technology
   - Focus on core functionality only
   - Skip advanced features

2. **Build a minimal prototype:**
   - **If using RAG:** Simple document Q&A with one PDF
   - **If using LangChain:** Basic agent with 1-2 tools
   - **If using n8n:** Simple workflow with manual trigger
   - **If using LangGraph:** Minimal state machine with 2-3 nodes

3. **Test the prototype:**
   - Verify core functionality works
   - Identify any technical challenges
   - Document what you learned

4. **Update your project plan:**
   - Note any changes needed based on prototype
   - Adjust timeline if necessary
   - Update risk assessment

**Example minimal prototype:**
- Single PDF document in vector database
- Simple LangChain agent with RAG
- Basic question-answering interface
- No integrations, no scheduling, no error handling (yet)

---

## Submission Guidelines

Submit one `lab_proof.md` with the code or workflow export, one run or query with its input, the evidence it produced, the final output, and one failure or limitation you hit.

- Make `lab_proof.md` the entry point for the reviewer.
- Keep supporting files next to it and link them from `lab_proof.md`.

## Extension Activities (Optional)

1. **Detailed technical design:**
   - Create architecture diagrams
   - Design data flow
   - Specify API contracts
   - Define data models

2. **Cost analysis:**
   - Estimate API costs
   - Calculate infrastructure costs
   - Compare different technology options
   - Create budget projection

3. **Full prototype:**
   - Build complete MVP (not just minimal)
   - Implement all core features
   - Add error handling and monitoring
   - Deploy to staging environment

4. **User research:**
   - Interview potential users
   - Validate use case assumptions
   - Gather feedback on MVP scope
   - Refine project plan based on feedback

5. **Deployment planning:**
   - Design deployment architecture
   - Plan monitoring and logging
   - Define rollback procedures
   - Create runbook for operations

---

## Resources

- [LangChain Use Cases](https://docs.langchain.com/use_cases/)
- [LangGraph Patterns](https://langchain-ai.github.io/langgraph/tutorials/)
- [RAG Implementation Guide](https://www.pinecone.io/learn/retrieval-augmented-generation/)
- [n8n Use Cases](https://n8n.io/use-cases/)
- [Project Planning Templates](https://www.atlassian.com/software/confluence/templates/project-plan)

---

## Troubleshooting

**Issue:** Can't decide on use case
- **Solution:** Start with a problem you understand well, choose something with clear success criteria, pick a use case that's not too complex for your first project

**Issue:** Technology selection unclear
- **Solution:** Start simple (basic LangChain agent), add complexity only if needed, refer to module-3 lessons on when to use each technology, ask: "What's the simplest solution that works?"

**Issue:** MVP scope too large
- **Solution:** Cut features aggressively, focus on one core user journey, remember: MVP should take days/weeks, not months, you can always add features later

**Issue:** Can't identify risks
- **Solution:** Think about what could go wrong technically, consider business/user adoption risks, research similar projects that failed, ask: "What assumptions am I making?"

**Issue:** Project plan feels incomplete
- **Solution:** That's okay - plans evolve, focus on the next phase in detail, leave later phases as high-level, update plan as you learn more

## Progressive tips and templates

Use this section after you try the core path.

### Tip 1: Complete one checkpoint

Finish one task and record its evidence before you start the next task.

### Tip 2: Open only the help for the current task

If the lab contains a collapsed code block, open the block for the current step. The block is a partial template. It is not the complete solution.

### Tip 3: Ask for one missing piece

If you are stuck, state the task, the result you expected, the result you observed, and the smallest check you tried.

## Learning flow and CFU

Use this workflow for the lab.

1. Complete the core path before you start optional work.
2. Work on one step at a time. Use a 20-minute work block.
3. After each block, write one sentence: what changed, what you observed, or what you will check next.
4. If you are stuck for 10 minutes, stop. Record the symptom, two possible causes, and the smallest next check.
5. Use AI for explanation, review, or debugging. Keep the final code, evidence, and decisions in your own files.

### CFU check

Submit `lab_proof.md` with these five items:

- The lab goal and the artifact that you changed.
- One input or run and the evidence that it produced.
- The final output.
- One failure, limitation, or unanswered question.
- One reusable rule for your next lab.

Use short sentences. Name files, commands, inputs, and outputs. This check supports clear technical writing, focused task steps, and structured reflection.
