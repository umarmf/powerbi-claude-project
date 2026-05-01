# The Traditional Levels of Data Modeling

**Source:** [Practical Data Modeling - Substack](https://practicaldatamodeling.substack.com/p/the-traditional-levels-of-data-modeling)

**Author:** Joe Reis

**Description:** A High-Level Look at Conceptual, Logical, and Physical Data Modeling

---

## Introduction

The traditional levels of data modeling are **conceptual**, **logical**, and **physical**. These flow linearly from high-level conceptualization to physical implementation.

This guide focuses on the **what** and **why** of these levels, rather than diving straight into implementation details. Understanding these levels is the heart and soul of data modeling.

## Overview

The three levels of data modeling form a hierarchy:

```
Conceptual (CDM) → Logical (LDM) → Physical (PDM)
     High              Medium              Low
   Abstraction      Structure        Implementation
```

## Conceptual Data Model (CDM)

### What It Is

Conceptual data modeling is the initial and highest level of data modeling. At this stage, your goal is to capture the **big picture**—what are the fundamental concepts you're modeling and how do they relate to each other?

### Key Activities

- **Listen to "The Business"** — domain experts and people in the trenches who understand how things work
- **Learn the "language of the business"** — identify core concepts necessary to model a domain, subject area, or business process
- **Focus on clarity, structure, and shared understanding** at the highest level of abstraction

### What You're NOT Doing Yet

- Worrying about specific implementation details
- Designing database tables
- Defining data types

### The Data Town Plan

John Giles, a conceptual data modeling expert, calls the CDM a "**town plan**." Just as you'd design a town intentionally rather than letting it grow organically, a Data Town Plan:

- Starts top-down with the big picture
- Avoids getting buried in costly and unnecessary detail
- Embraces the helicopter-views of business leaders
- Leaves technical details to IT professionals

You're trying to understand **what is** and **what could be**.

### The CDM as a Communication Tool

The CDM brings business and technical stakeholders together on a shared vision for how the business operates and how that's translated into data. **Without the business feeling involved and understanding the data model, your results will not have nearly as much impact.**

At some point, the business will ask:
- "What does this data mean?"
- "This data is wrong!"

So bring the business along for the ride using the CDM as the basis of shared understanding.

### Practical Tips for Conceptual Modeling

1. **Stay alert** — read documentation, observe workflows, notice what people say
2. **Listen for recurring words and phrases** — common and shared vocabulary will help you identify essential business concepts
3. **Keep it low-tech at the start** — pen and paper, or a whiteboard and markers
4. **Sketch while talking with stakeholders** — ask if what you're drawing makes sense
5. **Remember: drawing promotes conversation and questions**

> "The most important thing a data modeler can do is ask questions. Data modeling is not about drawing, it's about questioning."
> — Larry Burns

> "The data model itself is not as important as the **conversations** the data model promotes."
> — Larry Burns

### Core Principle

The heart of conceptual modeling is **discovering the things necessary to the business and how these things relate to each other.**

## Logical Data Model (LDM)

### What It Is

If the CDM is a town plan—an abstract view of how everything fits together—then the LDM is where we start **sketching the blueprints** for the actual buildings, roads, etc.

The LDM is an intermediate step between conceptual and physical data modeling.

### Key Characteristics

- **Technology agnostic** — not choosing storage engines or optimizing queries yet
- **More detailed than CDM** — defines attributes (columns), relationships (one-to-many, many-to-many)
- **Shapes CDM ideas** into something a data system *could* implement

### Modeling Options

You might model using:
- **Relational model** — normalize your data
- **Star Schema** — for analytical models
- **Document database patterns** — favor embedded relationships

The choice depends on your use case.

### Common Pitfalls to Avoid

1. **Skipping logical modeling** — jumping straight to physical implementation
   - You'll inevitably end up reworking your crappy physical implementation
   - Don't do this

2. **Over-optimizing** — e.g., over-normalizing
   - Normalization is a tool, not a religion
   - Balance avoiding redundancy against breaking data apart more than your use case demands

3. **Over-modeling for the future**
   - Design should be "just in time"
   - Don't anticipate every hypothetical future scenario
   - Design for today's realities and evolve as needed

### The LDM as a Collaborative Tool

As with the conceptual model, the logical model is most powerful when used as a collaborative thinking tool:
- Validate your understanding
- Align your team
- Prepare for technical constraints and trade-offs you'll face at the physical layer

> "Decide what data you want first, then decide how to best represent it in storage. Physical design should always be done after logical design."
> — Chris Date

## Physical Data Model (PDM)

### What It Is

You have your town blueprint (LDM), and now it's time to **build**. The physical data model translates abstract relationships and normalized tables into actual database objects.

### What You Specify

When moving from LDM to PDM, you're now tying your design to a specific technology or platform:

- **Specific data types** — VARCHAR, DATE, FLOAT, etc.
- **Indexes** — primary, secondary, composite
- **Partitioning strategies**
- **Constraints** — uniqueness, NOT NULL, referential integrity
- **Tablespaces, storage formats** — columnar vs. row

### Example

Your logical model may define a `Customer.Email` attribute. In the physical model, you'll decide:
- Should it be `VARCHAR(255)`?
- How is it indexed?
- Is it nullable?
- What constraints should be applied?

### Technology Considerations

The decisions you make are heavily influenced by your data platform's capabilities and limitations:

**Relational Database (e.g., Postgres):**
- Focus on building normalized tables
- Add indexes where appropriate

**Analytical Database (e.g., Snowflake):**
- Consider column reads/writes
- Understand separation of compute and storage
- Evaluate micropartitions
- Choose between Star Schema, one big table, or Data Vault

### Performance and Governance

At the physical level, you're thinking about:
- **Query performance** — which queries matter most?
- **Ingestion performance** — how will you load data efficiently?
- **Storage efficiency** — is it cost-effective?
- **Security and governance** — what data is visible to whom?

### Meeting User Requirements

The physical model must meet both:
1. **Conceptual requirements** — from the CDM
2. **User requirements** — usability, SLAs, performance expectations

This is where conversations with stakeholders from the conceptual modeling exercises come back.

### The Analogy

- **Conceptual model** = the vision
- **Logical model** = the blueprint
- **Physical model** = the infrastructure (concrete, wood, steel, PVC pipe, wires, etc.)

## Key Takeaways

1. **The three levels serve distinct purposes:**
   - **Conceptual** — shared business understanding, highest abstraction
   - **Logical** — structured design, technology-agnostic
   - **Physical** — platform-specific implementation

2. **Don't skip levels:**
   - Jumping straight to physical implementation leads to rework
   - Each level builds on the previous one

3. **Collaboration is key:**
   - The CDM brings business and technical stakeholders together
   - Use models as tools to promote conversation, not just as artifacts

4. **Questions over drawings:**
   - Data modeling is about questioning, not just drawing diagrams
   - The conversations the model promotes are more important than the model itself

5. **Design for today, not hypothetical futures:**
   - Keep designs "just in time"
   - Avoid over-optimization
   - Evolve as requirements change

6. **Balance is essential:**
   - Normalization is a tool, not a religion
   - Balance theoretical ideals with practical realities
   - Consider both conceptual clarity and physical performance

---

**Next Steps:** The following sections cover how to implement these levels with Entity-Relationship modeling, extending these levels to unstructured data, and much more.
