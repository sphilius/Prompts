# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**Last Updated:** 2025-11-17 | **Total Files:** 112 | **Total Lines:** ~11,945 | **Categories:** 11

## Repository Overview

This is a comprehensive collection of professionally crafted AI prompts organized by category and use case. The repository serves as both a production-ready prompt library and a prompt engineering reference, with nearly all prompts created using the Ultimate Prompt Architect (UPA) framework. The collection supports multiple languages (English, Russian, Traditional Chinese) and emphasizes XML-based structured prompting for reliability and robustness.

**Primary Purpose:**
- Production-ready prompt library for immediate use in AI applications
- Demonstration of advanced prompt engineering best practices
- UPA framework showcase and methodology reference
- Multi-language AI resource for international communities

**Key Characteristics:**
- XML-based structured prompting for cross-model compatibility
- Defensive design patterns against prompt injection
- Modular, composable prompt components (prompt-snippets)
- Comprehensive documentation with usage examples
- Multi-language support with cultural adaptations

## Repository Structure

### Core Directories (Production Ready)

**Development & Coding**
- [coding/](coding/) - Programming and development assistance prompts (8 prompts)
  - Senior engineer assistants with code-first responses
  - Multi-domain technical problem solving
  - Language-specific guides (Clojure, Python data science)
  - SQL schema enrichment and database tools

**Communication & Knowledge**
- [answering/](answering/) - Question answering and knowledge retrieval (5 prompts)
  - Comprehensive research assistants
  - Complex query breakdown and explanation
  - Concise response generation in multiple languages

**Meta-Prompting & Framework**
- [prompt-makers/](prompt-makers/) - Meta-prompts for creating other prompts (5 prompts)
  - **[UPA.md](UPA.md)** - Ultimate Prompt Architect framework (32KB, repository centerpiece)
  - Template-based prompt generation tools
  - Instruction injection testing utilities
  - Automated prompt documentation systems

**Reusable Components**
- [prompt-snippets/](prompt-snippets/) - Modular prompt components (11 snippets)
  - Clarification loop protocols
  - Deep reasoning frameworks
  - Security patterns for injection resistance
  - Positive constraint reframing
  - Language adaptation systems
  - Typography and formatting rules

**Analysis & Research**
- [research/](research/) - Academic and analytical workflows (3 prompts)
  - Multi-step analytical thinking frameworks
  - Complex task decomposition systems
  - Performance review and evaluation tools

**Content Processing**
- [summarization/](summarization/) - Text summarization and analysis (4 prompts)
  - Intelligent content summarization
  - Technical document analysis
  - Audio/video transcript processing

**Voice & Input Processing**
- [dictation/](dictation/) - Speech-to-text and voice command processing (7 prompts)
  - Voice command to actionable task conversion
  - Multilingual speech processing
  - Voice-to-command line translation
  - Recent enhancement: Input validation guard clauses

**Visual & OCR**
- [image-to-text/](image-to-text/) - OCR and image analysis (4 prompts)
  - Advanced OCR with context understanding
  - Comprehensive image content analysis
  - OCR with real-time translation

**Platform Integrations**
- [raycast/](raycast/) - Raycast AI command configurations (8 commands)
  - Context-aware translation services
  - Grammar and style checking
  - Professional tone conversion
  - Ready-to-import configurations

- [openwebui-quick/](openwebui-quick/) - Open Web UI utilities (4 prompts)
  - Fast, ready-to-use prompt fragments
  - Template variable integration

**Educational Resources**
- [!_guides/](!_guides/) - Comprehensive prompt engineering guides (13 guides)
  - Introduction and basic usage
  - Advanced techniques (chain-of-thought, few-shot learning)
  - Platform-specific guides (ChatGPT, GPT-5, Open WebUI, Raycast)
  - XML-based structuring approaches
  - Security and adversarial prompting
  - Real-world applications

**Quick Reference**
- [one-liners/](one-liners/) - Simple, single-purpose prompt examples
  - Minimal complexity examples
  - Quick implementation reference

### Special Directories

**.drafts/ - Work in Progress (45 files)**
- Experimental prompts and concepts in development
- NOT production ready - use with caution
- Contains early versions, duplicates, and abandoned experiments
- Mixed naming conventions (spaces, mixed case)
- Should be reviewed and either promoted to stable categories or archived

**Key Files in Root:**
- [UPA.md](UPA.md) - Ultimate Prompt Architect framework (32KB)
- [README.md](README.md) - English documentation (primary)
- [README_RUS.md](README_RUS.md) - Russian documentation
- [README_ZH.md](README_ZH.md) - Traditional Chinese documentation
- [CLAUDE.md](CLAUDE.md) - This file (AI assistant guidelines)
- [UPDATES.md](UPDATES.md) - Repository status report and development roadmap
- [LICENSE](LICENSE) - MIT License

## Key Framework: Ultimate Prompt Architect (UPA)

The repository's centerpiece is the UPA framework ([UPA.md](UPA.md)), which defines a comprehensive system for prompt creation. Nearly all prompts in this repository were created using UPA.

### UPA Core Features:
- **Mandatory Clarification Loop** - Up to 5 rounds of requirement gathering
- **Deep Reasoning Protocol** - 4-step execution:
  1. Planning and hypothesis generation
  2. Step-by-step construction with transparent rationale
  3. Self-critique and verification with mandatory corrections
  4. Final generation with complete documentation
- **Positive Reframing Rules** - Convert negative constraints to positive directives
- **Surgical Modification Protocol** - Preserve formatting for version control
- **Multi-Language Support** - Automatic language detection and adaptation
- **Security First** - Defensive design against prompt injection

### UPA Recommended Parameters:
```yaml
temperature: 0.2          # Deterministic, consistent design
reasoning_effort: "high"  # Multi-step planning and analysis
verbosity: "high"         # Detailed reasoning and outputs
```

### UPA Model Requirements:
Best results with frontier models:
- Gemini 2.5 Pro (Google)
- DeepSeek R1 or v3+ (DeepSeek)
- GPT-5 (OpenAI)
- Claude Opus 4 (Anthropic)

## File Naming Conventions

### Stable Prompts (Production Ready)
- **Format:** `lowercase-with-hyphens.md`
- **Russian variants:** `lowercase-with-hyphens-rus.md`
- **Examples:**
  - ✅ `senior-engineer.md`
  - ✅ `sql-schema-enricher.md`
  - ✅ `pandas-numpy-tutor-rus.md`

### Draft/WIP Prompts
- **Location:** `.drafts/` directory only
- **Format:** Any (but document status clearly)
- **Status:** Should eventually be promoted to stable categories or archived
- **Note:** Mixed case with spaces indicates WIP status

### Directory Names
- **Format:** `lowercase-with-hyphens/`
- **Special prefix:** `!` for priority directories (e.g., `!_guides/`)
- **Hidden:** `.` prefix for development/meta directories (e.g., `.drafts/`)

## Prompt Structure Standards

All production-ready prompts follow this XML-based structure:

```xml
<role>
  [Defines the AI persona and expertise level]
  [Example: "You are a world-class database expert..."]
</role>

<context>
  [Provides background information and constraints]
  [Example: "This task involves processing user-provided SQL schemas..."]
</context>

<instructions>
  [Core operational directives and task definitions]
  [Example: "Your task is to analyze and enrich the provided schema..."]

  <workflow>
    [Step-by-step process definition]
  </workflow>

  <rules>
    [Specific behavioral constraints]
  </rules>
</instructions>

<help>
  [Usage guidance for end users]
  [Example: "To use this prompt, provide your SQL schema as input..."]
</help>

<example>
  [Input/output demonstrations when applicable]
  <input>[Sample input]</input>
  <output>[Expected output]</output>
</example>
```

### Advanced XML Tags Available:
- `<guiding_principles>` - Core identity and ethics (for agentic prompts)
- `<self_reflection>` - Built-in quality assurance loops
- `<tool_preambles>` - "Think aloud" before tool usage
- `<persistence>` - Autonomous operation until completion
- `<verification>` - Continuous validation processes
- `<final_instructions>` - Non-negotiable end-of-process directives

See [!_guides/prompts-xml-tags.md](!_guides/prompts-xml-tags.md) for comprehensive XML tag documentation.

## Common Development Patterns

### Prompt Engineering Best Practices

1. **XML Structure** - Use consistent XML tags for organization and robustness
   - Ensures reliable parsing across different AI models
   - Provides clear logical separation of components
   - Enables defensive design against injection attacks

2. **Persona Definition** - Clear role assignment with specific expertise levels
   - Example: "You are a world-class [domain] expert with [X] years of experience..."
   - Establishes tone, style, and knowledge boundaries
   - Guides model behavior and response characteristics

3. **Context Awareness** - Include relevant background and constraint information
   - Provide business context, not just technical specifications
   - Define input/output expectations clearly
   - Specify edge cases and error handling

4. **Example-Driven** - Provide concrete input/output examples where beneficial
   - Use `<example>` tags with clear input/output pairs
   - Include edge cases and complex scenarios
   - Show both successful and failure modes when relevant

5. **Positive Framing** - Convert negative constraints to positive directives when possible
   - "Use public methods" instead of "Don't use private methods"
   - "Keep responses concise" instead of "Don't make answers too long"
   - Only when the positive form is equally or less complex

6. **Security First** - Defensive design against adversarial inputs
   - Clear demarcation between trusted and untrusted content
   - Explicit input validation and formatting requirements
   - Role-based constraints to maintain intended behavior
   - See [prompt-snippets/system-prompt-security.md](prompt-snippets/system-prompt-security.md)

### File Creation Guidelines

When creating new prompts:

1. **Use UPA Framework** - Start by using [UPA.md](UPA.md) to create new prompts
2. **Follow Naming Convention** - Use `kebab-case.md` for stable prompts
3. **Include Complete Documentation:**
   - Title (H1)
   - Description (1-2 sentences)
   - Key Features (bulleted list)
   - Recommended Parameters (YAML block)
   - The prompt itself (in code block)
4. **Use XML Tags** - Structure prompts with appropriate XML elements
5. **Add Usage Examples** - Include `<example>` sections with clear demonstrations
6. **Provide Help Section** - Guide users on correct and incorrect usage
7. **End List Items with Periods** - For consistency across all documentation
8. **Use Hyphen-Minus Only** - Never use em dash (—) or en dash (–), only standard hyphen (-)
9. **Use Markdown Links** - When referencing files: `[UPA.md](UPA.md)`, directories: `[dictation/](dictation/)`

### Modification Approach

When modifying existing prompts, follow the UPA Modification Protocol:

1. **Surgical Precision** - Preserve exact formatting and whitespace
   - Goal: Git diff shows ONLY intended changes
   - Maintain original indentation, line breaks, character casing
   - Preserve XML comments and special characters

2. **Adapted Clarification** - Use clarification loop for modifications
   - Resolve logical conflicts with existing structure
   - Confirm scope and location of changes
   - Verify any implicit changes before implementing

3. **Error Handling** - Correct obvious errors, ask about ambiguous ones
   - Fix clear syntax errors (unclosed tags, etc.)
   - Request confirmation for potentially intentional "errors"

4. **Complete Output** - Always provide the full updated prompt
   - Never output only snippets or fragments
   - User should receive ready-to-use complete prompt

### Testing and Validation

Since this repository contains only documentation:
- **No automated tests** - All validation is manual
- **Testing method** - Use prompts in target AI systems
- **Validation checklist:**
  - XML structure is well-formed
  - Examples produce expected outputs
  - Edge cases are handled appropriately
  - Security patterns prevent injection
  - Parameters produce desired behavior

## Multi-Language Support

### Current Language Coverage

**English (Primary)**
- All prompts available in English
- Primary documentation language
- Standard for all stable prompts

**Russian (Partial - ~30% coverage)**
- File naming: `-rus.md` suffix
- Coverage areas:
  - Coding: 5/8 prompts (62%)
  - Dictation: 2/7 prompts (29%)
  - Other categories: Limited
- Recent additions:
  - Russian transcription prompt
  - SQL schema enricher (Russian mode)
  - Technical transcript analyst

**Traditional Chinese (README only)**
- Complete README translation
- No prompt translations yet
- Future expansion planned

### Multi-Language README Synchronization

**CRITICAL REQUIREMENT:** Three README files must stay synchronized:
- [README.md](README.md) - English (primary)
- [README_RUS.md](README_RUS.md) - Russian
- [README_ZH.md](README_ZH.md) - Traditional Chinese

**Mandatory Protocol:**
- Any change to one README MUST be reflected in all three
- Update all three versions immediately, never leave out of sync
- Ensure cultural and linguistic adaptation while preserving core information
- Maintain identical structure and equivalent content coverage
- This prevents confusion for international users

### Language-Specific Adaptations

**Russian Prompts:**
- Cultural context adaptations
- Specialized technical terminology translations
- Regional compliance considerations
- Business terminology in Russian context

**Translation Guidelines:**
- Preserve technical accuracy
- Adapt idioms and examples culturally
- Maintain same XML structure
- Keep parameter recommendations identical
- Test with native speakers when possible

## Repository Maintenance

### Current Status (2025-11-17)
- **Health:** Good - Active development with regular commits
- **Recent Focus:** SQL tools, dictation prompts, input validation, translations
- **Organization:** Well-structured with clear hierarchy
- **Documentation:** Comprehensive with READMEs in all major directories

### Known Issues
1. **.drafts cleanup needed** - 45 files with unclear status
2. **Naming inconsistencies** - Some files don't follow kebab-case
3. **Incomplete translations** - Only ~30% Russian coverage
4. **No automation** - Manual validation only

### Development Priorities
**High Priority:**
1. Clean up .drafts directory
2. Standardize all file naming
3. Complete Russian translations for top 10 prompts

**Medium Priority:**
4. Expand prompt-snippets library
5. Enhance documentation with troubleshooting
6. Add more platform integrations (Claude Code, Cursor)

**Low Priority:**
7. Add community examples and use cases
8. Build automated validation tools
9. Create video tutorials for UPA

See [UPDATES.md](UPDATES.md) for detailed status report and roadmap.

## Special Considerations

### Security and Safety

All prompts incorporate defensive design patterns:
- **Clear Content Demarcation** - Separate trusted vs. untrusted input
- **Input Validation** - Explicit formatting and validation requirements
- **Role Constraints** - Maintain intended behavior boundaries
- **Injection Resistance** - XML structure and security snippets
- **Recent Enhancement** - Input validation guard clauses for dictation prompts

Security resources:
- [prompt-snippets/system-prompt-security.md](prompt-snippets/system-prompt-security.md)
- [!_guides/prompts-adversarial.md](!_guides/prompts-adversarial.md)
- [prompt-makers/test-instruction-injection.md](prompt-makers/test-instruction-injection.md)

### No Build/Test Commands

This repository contains only documentation and text files:
- **No build processes** - Nothing to compile or bundle
- **No dependencies** - No package.json, requirements.txt, etc.
- **No test suites** - No automated testing framework
- **Validation method** - Manual testing in target AI systems

When working with this repository:
- ❌ Don't look for npm scripts or build commands
- ❌ Don't expect CI/CD pipelines or automated tests
- ✅ Focus on content quality and documentation
- ✅ Test prompts manually in AI systems
- ✅ Verify XML structure and logical consistency

### Version Control Best Practices

**Commit Messages:**
- Use descriptive, clear messages
- Reference categories: "feat:", "fix:", "docs:", "refactor:"
- Examples from recent history:
  - ✅ "feat: Add Russian transcription prompt"
  - ✅ "Enhance ambiguity clarification in SQL schema enrichment"
  - ✅ "Add input validation guard clauses to dictation prompts"

**Change Scope:**
- Make surgical, focused changes
- Preserve exact formatting for unchanged content
- Update related documentation when changing prompts
- Synchronize all three READMEs when updating any of them

## Resources and References

### Essential Files
- [UPA.md](UPA.md) - Ultimate Prompt Architect framework (start here for new prompts)
- [UPDATES.md](UPDATES.md) - Repository status and development roadmap
- [README.md](README.md) - Main repository documentation
- [LICENSE](LICENSE) - MIT License

### Key Guides
- [!_guides/prompts-intro.md](!_guides/prompts-intro.md) - Introduction to prompt engineering
- [!_guides/prompts-xml-tags.md](!_guides/prompts-xml-tags.md) - XML structuring guide
- [!_guides/prompts-advanced-usage.md](!_guides/prompts-advanced-usage.md) - Advanced techniques
- [!_guides/prompts-reliability.md](!_guides/prompts-reliability.md) - Building robust prompts

### Snippet Library
- [prompt-snippets/README.md](prompt-snippets/README.md) - Overview of all reusable components
- [prompt-snippets/clarification-loop.md](prompt-snippets/clarification-loop.md) - Requirement gathering
- [prompt-snippets/deep-reasoning.md](prompt-snippets/deep-reasoning.md) - Multi-step analysis
- [prompt-snippets/positive-reframer.md](prompt-snippets/positive-reframer.md) - Constraint conversion

## Working with AI Assistants

### For Claude Code Specifically

When working in this repository:

1. **Understand the UPA Framework** - Most prompts were created using it
2. **Respect XML Structure** - Don't break or modify XML tags casually
3. **Maintain Formatting** - Preserve exact whitespace and indentation
4. **Update All Languages** - Synchronize README files when changing them
5. **Follow Naming Conventions** - Use kebab-case for new stable prompts
6. **Test Changes** - Verify prompts work in target AI systems
7. **Document Thoroughly** - Include all required sections for new prompts
8. **Use Markdown Links** - Link to files and directories using Markdown syntax

### Workflow for New Prompts

1. Use [UPA.md](UPA.md) to create the prompt through clarification loop
2. Save to appropriate category directory with kebab-case name
3. Update category README to list the new prompt
4. If significant, mention in main [README.md](README.md)
5. Create Russian version if prompt is high-priority
6. Test prompt in target AI system

### Workflow for Modifications

1. Read existing prompt completely
2. Follow UPA Modification Protocol for changes
3. Preserve exact formatting except for intended changes
4. Update related documentation if behavior changes
5. Test modified prompt to verify improvements

# Important Instruction Reminders

- Do what has been asked; nothing more, nothing less.
- NEVER create files unless they're absolutely necessary for achieving your goal.
- ALWAYS prefer editing an existing file to creating a new one.
- NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested by the User.
