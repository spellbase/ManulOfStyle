# Extensible Manual of Style for Technical Publications. Overview and Usage Guide

## Overview

The Extensible Manual of Style for Technical Publications (MANUL) is a set of interconnected standards for writing and reviewing technical texts. MANUL is intended for technical writers and technical communication engineers. Technical writers can apply MANUL directly to their texts. Technical communication engineers can combine and customize MANUL standards for their workgroups and use the resulting standards in skills for AI agents.

This guide covers the following subjects:

- Requirements
- Information Types
- Assembly of Local Standards
- Customization of MANUL
- Application of MANUL
- Development of MANUL

## Requirements

Conventional manuals of style devote much of their content to lyrical explanations of why authors should write good texts and avoid writing poor ones. The actual rules are often vague and ambiguous, leaving much room for interpretation. Conventional manuals of style also prescribe certain words and *sentence patterns* and condemn others. Once published, a conventional manual of style is treated as a sacred text, like the Bible.

MANUL consists of granular *requirements*, each with a unique identifier. Compliance with a MANUL *requirement* can be assessed against a particular text either formally or through a well-defined judgment. The following table gives an example of a *requirement* governing pronoun references.

| ID          | Requirement                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| R.GRTD.1110 | Pronouns must refer only to subjects explicitly mentioned earlier in the same paragraph. |

To check compliance with *requirement* R.GRTD.1110, a reviewer establishes which subject a pronoun refers to. The reviewer then checks whether the subject is explicitly mentioned earlier in the same paragraph. If the paragraph violates the *requirement*, the reviewer can report the violation by its identifier.

Some MANUL *requirements* can be checked entirely formally. For instance, *requirement* R.MDFT.0010 specifies the Markdown heading level for the document title. A linter can determine whether the document title is formatted as a level-one heading by analyzing the Markdown markup. *Requirements* of this kind do not require an interpretation of the meaning of the text.

A MANUL standard also contains uniquely identified *directives*, examples, and *extension points* as applicable. *Directives* explain how to comply with *requirements*. Examples demonstrate the application of *requirements* and *directives*. *Extension points* identify where further specialization is needed. The granular structure makes MANUL suitable for human writing and review, agentic writing, and linting.

## Information Types

An *information type* is a category of text intended to present a certain type of subject from a certain type of aspect. Modern component-based writing relies on *information types*. The use of the same *information type* for parallel subjects allows readers to find corresponding information in corresponding parts of the text. MANUL therefore treats *information types* as a fundamental principle of technical writing.

MANUL specifies a template for an *information type*. The template identifies the constituent parts of the text snippet, referred to as *rubrics*. The template specifies the content, order, mandatory status, and multiplicity of the *rubrics*. The template also prescribes *sentence patterns* where applicable. These properties make it possible to verify whether a text snippet conforms to the *information type* used to represent its subject.

MANUL does not prescribe which *information types* an author must use in a particular document. The author chooses *information types* according to the information needs of the *target audience*. Once an author has chosen an *information type* to describe a subject from a certain aspect, the author uses the same *information type* for parallel subjects described from that aspect.

## Assembly of Local Standards

A *local standard* is a set of MANUL standards selected for the needs of a particular author or workgroup and customized as needed. MANUL addresses technical writing along several axes. An author can combine standards along these axes according to the characteristics of the documents the author produces. The axes of MANUL and their scope are described in the table below.

| Axis                       | Scope                                                                                                                        |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| General writing principles | Development of comprehensible technical texts, from word choice to document-wide narratives                                  |
| Information types          | Structuring of descriptive, instructive, and prescriptive content                                                            |
| Subject domains            | Documentation of domains such as command-line programs, graphical user interfaces, mobile applications, and back-end systems |
| Text formats               | Formatting of technical texts in formats such as Markdown and DITA                                                           |
| Natural languages          | Specialization of writing rules for natural languages                                                                        |

In the most straightforward case, an author selects a standard for *information types*, a subject domain, a text format, and a natural language. The author combines the selected standards with Generic Requirements for a Technical Document (GRTD).

Partial combinations are also possible. An author can omit specialization along any of the axes, provided that the prerequisites of the selected standards are satisfied. In the simplest case, an author can apply GRTD without any specialized standards.

MANUL is not limited to technical writing in English. A standard for a particular natural language specifies the vocabulary, grammatical constructions, and *sentence patterns* appropriate to that language. Congratulations to the non-English-speaking part of the world!

To assemble a *local standard*, perform the following steps:

1. Read Basic Terms and Definitions and Standard Structure and Extending Standards.
2. Include GRTD as the root standard.
3. Select specialized standards along the axes relevant to your documents. Include the prerequisite standards specified in the selected standards.
4. Develop any missing standards that you need for further specialization.
5. Customize the selected standards as needed. For information on customization, see Customization of MANUL.

For example, consider a workgroup that produces requirements specifications for back-end systems in Armenian using Markdown. The table below lists the standards the workgroup would combine in its *local standard* and indicates their availability in MANUL.

| Axis                       | Standard                                                                     | Availability    |
| -------------------------- | ---------------------------------------------------------------------------- | --------------- |
| General writing principles | Generic Requirements for a Technical Document                                | Available       |
| Information types          | General-Purpose Information Types and Prescriptive Content Information Types | Available       |
| Subject domains            | Standard for back-end systems                                                | To be developed |
| Text formats               | Technical Text Formatting in Markdown                                        | Available       |
| Natural languages          | Standard for technical writing in Armenian                                   | To be developed |

The workgroup can develop the missing standards or start using a partial combination of the available standards.

## Customization of MANUL

MANUL is organized as a hierarchy of standards. A standard at a further level of the hierarchy can modify the provisions of a superior standard. An author can therefore adapt MANUL to a particular project without editing the superior standards.

A standard at a further level can apply either of the following treatments to an individual *requirement*, *directive*, or example of a superior standard:

- Redefinition
- Cancellation

Redefinition overrides an entry of a superior standard with a replacement entry that has the same identifier. Cancellation declares an entry of a superior standard void. The identifiers enable authors to modify individual provisions without reproducing the entire superior standard.

An *extension point* identifies where a superior standard can be extended. A standard at a further level can introduce additional content and associate it with the *extension point* by referring to its identifier. *Extension points* themselves cannot be redefined or cancelled.

For instructions on customizing MANUL, see Standard Structure and Extending Standards.

## Application of MANUL

### Ways of Applying MANUL

An author or workgroup can use MANUL directly or use a *local standard* assembled from MANUL. The applicable standards can be used for the following kinds of work:

- Human Writing and Review
- Agentic Writing and Review
- Formal Verification Using Linters

### Human Writing and Review

Technical writers can read the applicable standards and follow their *requirements* when writing technical texts. During a review, a technical writer can check the text against individual *requirements*. A review comment can identify a violation by the identifier of the violated *requirement*.

### Agentic Writing and Review

The standards selected for a particular project can be packaged into a skill for an AI writing agent. The same standards can guide the agent when generating text and provide criteria for checking the text.

To prepare a skill for an AI writing agent, perform the following steps:

1. Assemble a *local standard* for the technical texts the agent will generate or review.
2. Include the selected standards, their prerequisite standards, and their customizations in the skill. Use a skill format supported by the agent.
3. Instruct the agent to apply the *requirements* of the *local standard* when generating text.
4. Instruct the agent to check the text against the *requirements* of the *local standard*. Specify that the agent must identify the violated *requirements* by their identifiers when reporting violations.

The resulting skill enables the agent to use the same writing standard as the technical writers in the workgroup.

### Formal Verification Using Linters

*Requirements* that can be checked formally provide a basis for linter rules. A technical communication engineer can implement a linter rule for an applicable MANUL *requirement* and associate the rule with the *requirement identifier*. A linter can then report a violation using the same identifier a human reviewer or AI agent would use.

## Development of MANUL

MANUL is a work in progress, but technical writers and technical communication engineers can start applying the existing standards now. Anyone is welcome to improve MANUL by refining its existing standards or contributing new standards.