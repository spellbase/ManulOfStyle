# Extensible Manual of Style for Technical Publications. Overview and Usage Guide

## Overview

The Extensible Manual of Style for Technical Publications (MANUL) is a set of interconnected standards for writing and reviewing technical texts. MANUL is intended for technical writers and technical communication engineers.

Authors can combine and customize MANUL standards to produce a *local standard* for their workgroup. The same *local standard* can govern human writing and review, agentic writing and review, and formal verification using linters.

## Requirements

Conventional manuals of style devote much of their content to lyrical explanations of why authors should write good texts and avoid writing poor ones. The actual rules are often vague and ambiguous, leaving much room for interpretation. Once published, a conventional manual of style is treated as a sacred text, like the Bible.

MANUL consists of granular *requirements*, each with a unique identifier. Compliance with each *requirement* can be assessed either formally or through a well-defined judgment. Unique identifiers allow human reviewers, AI agents, and linters to refer unambiguously to the same *requirements*. The following table gives an example.

| ID          | Requirement                                                                              |
|-------------|------------------------------------------------------------------------------------------|
| R.GRTD.1110 | Pronouns must refer only to subjects explicitly mentioned earlier in the same paragraph. |

Some MANUL *requirements* can be checked entirely formally. For instance, a linter can verify compliance with R.FMDN.0010, which requires the document title to be formatted as a level-one Markdown heading.

A MANUL standard can also contain uniquely identified *directives*, examples, and *extension points*. *Directives* explain how to comply with *requirements*, while *extension points* identify where a standard can be extended.

## Information Types

An *information type* is a category of text intended to describe subjects of a particular kind with respect to a particular aspect. Modern component-based writing relies on *information types* to ensure that readers can find corresponding information in corresponding parts of the text.

MANUL specifies *information types* through templates. Each template defines the content, order, mandatory status, and multiplicity of its constituent parts, referred to as *rubrics*. Where applicable, the template also prescribes *sentence patterns*.

Authors choose *information types* according to the information needs of the *target audience*. Parallel subjects described with respect to the same aspect must be represented using the same *information type*.

## Assembly of Local Standards

MANUL standards address technical writing along several axes. Authors combine and customize standards according to the characteristics of their documents.

| Axis               | Scope                                                         |
|--------------------|---------------------------------------------------------------|
| General principles | General requirements from word choice to document narratives  |
| Information types  | Text structure and development of ideas                       |
| Subject domains    | Concepts and terminology for a product or technology          |
| Text formats       | Format features for concepts and text structures              |
| Natural languages  | Vocabulary, terminology, and syntax for a natural language    |

In the most straightforward case, an author selects standards for the relevant *information types*, subject domain, text format, and natural language. The author combines the selected standards with Generic Requirements for a Technical Document (GRTD).

Partial combinations are also possible. An author can omit specialization along any of the axes, provided that the prerequisites of the selected standards are satisfied. In the simplest case, an author can apply GRTD without any specialized standards.

MANUL is not limited to technical writing in English. Congratulations to the non-English-speaking part of the world!

To assemble a *local standard*, perform the following steps:

1. Read *Basic Terms and Definitions* and *Standard Structure and Extending Standards*.
2. Include GRTD as the root standard.
3. Select specialized standards along the axes relevant to your documents. Include the prerequisite standards specified in the selected standards.
4. Develop any missing standards that you need for further specialization.
5. Customize the selected standards as needed. For information on customization, see Customization of MANUL.

### Sample local standard

The repository contains a sample *local standard*, EN-DEFAULT, for prescriptive and instructive technical texts in English Markdown. EN-DEFAULT includes the following specialized standards:

- Information types: Prescriptive Content Information Types (PCIT) and Instructive Content Information Types (ICIT).
- Natural language: Requirements for Technical Text in English (EN).
- Text format: Technical Text Formatting in Markdown (FMDN).

Generic Requirements for a Technical Document (GRTD) and General-Purpose Information Types (GPIT) apply through the prerequisite directives in PCIT and ICIT. EN-DEFAULT omits subject-domain specialization.

[EN-DEFAULT local standard][endef]

[endef]: https://github.com/spellbase/ManulOfStyle/blob/master/samples/enDefault/Local_Standard.md

To prepare a *local standard* for CLI requirement specifications in English Markdown, an author can add Command Line Interface (DCLI).

## Customization of MANUL

MANUL standards form a hierarchy in which a subordinate standard can modify the provisions of a superior standard without editing it.

A subordinate standard can modify *requirements*, *directives*, and examples of a superior standard in two ways:

- **Redefinition:** overrides an inherited entry with an entry having the same identifier.
- **Cancellation:** declares an entry void.

A subordinate standard can extend a superior standard by associating additional content with an *extension point* through its identifier. *Extension points* themselves cannot be redefined or cancelled.

For instructions on customizing MANUL, see *Standard Structure and Extending Standards*.

## Application of MANUL

### Human Writing and Review

Technical writers follow the *requirements* when writing and reviewing texts. Review comments can identify violations by their requirement identifiers.

### Agentic Writing and Review

To prepare a skill for an AI writing agent, perform the following steps:

1. Assemble a *local standard* for the texts the agent will generate or review.
2. Include the standards, their prerequisites, and customizations in the skill.
3. Instruct the agent to apply the *requirements* when generating and reviewing texts and to identify violated *requirements* by their identifiers.

As an alternative to packaging a skill, an author can supply the chatbot with the *local standard* and provide access to all the standards it references, including their prerequisites.

### Formal Verification Using Linters

Technical communication engineers can implement linter rules for formally verifiable *requirements*. Linters can report violations using the corresponding requirement identifiers.

## Development of MANUL

MANUL is a work in progress. Anyone is welcome to apply the existing standards, improve their *requirements*, and contribute new standards.