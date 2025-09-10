# Newsletter Generator - Claude Code Sub-Agent System

A sophisticated newsletter generation system that leverages Claude Code's sub-agent architecture to research, write, edit, and publish professional newsletters.

## Overview

This project implements a custom slash command `/newsletter` that orchestrates four specialized sub-agents to create high-quality newsletters based on reference sources and specified categories.

## Features

- **Multi-Agent Architecture**: Uses 4 specialized Claude Code sub-agents working in sequence
- **Bilingual Support**: Creates newsletters in English or French with native-level fluency
- **Reference-Based Learning**: Analyzes existing newsletters to understand patterns and styles
- **Category-Specific Generation**: Creates targeted content for different topics
- **Automated Workflow**: From research to publishing, fully automated pipeline
- **Language-Aware Organization**: Proper file structure and metadata for bilingual content
- **Agent Activity Tracing**: Complete audit trail of each sub-agent's activities with simple text logs
- **AI Hallucination Prevention**: State-of-the-art evaluation techniques to ensure factual accuracy

## Project Structure

```
newsletter/
├── .claude/
│   ├── commands/
│   │   └── newsletter.md        # Slash command configuration
│   └── agents/                  # Specialized sub-agents
│       ├── researcher.md        # Research & analysis agent
│       ├── writer.md           # Content creation agent
│       ├── editor.md           # Editorial enhancement agent
│       └── publisher.md        # Publication management agent
├── references.txt               # Newsletter reference sources
├── output/                      # Generated newsletters directory
│   ├── newsletters/             # Published newsletters by category/language
│   └── logs/                   # System logs and agent activity traces
│       ├── agents/             # Individual agent trace files
│       │   ├── researcher/     # Research activity traces
│       │   ├── writer/         # Content creation traces  
│       │   ├── editor/         # Editorial process traces
│       │   └── publisher/      # Publication activity traces
│       └── publication_*.json  # Publication tracking logs
└── README.md                    # This file
```

## Sub-Agent Workflow

1. **Researcher Agent**: Analyzes reference newsletters for patterns and insights + traces all research activities
2. **Writer Agent**: Creates original content based on research in target language + traces content decisions  
3. **Editor Agent**: Polishes content with cultural context + AI hallucination prevention + traces improvements made
4. **Publisher Agent**: Saves and organizes the final output with language-specific structure + traces file operations

## Usage

### Basic Command

```bash
/newsletter "Category Name" [Language]
```

### Examples

Generate an AI & Technology newsletter in English (default):
```bash
/newsletter "AI & Technology"
/newsletter "AI & Technology" "English"
```

Generate a Business & Finance newsletter in French:
```bash
/newsletter "Business & Finance" "French"
```

Generate a Developer Tools newsletter in English:
```bash
/newsletter "Developer Tools" "English"
```

### Language Options

- **English** (default): Creates content with English expressions and cultural context
- **French**: Creates native French content with appropriate cultural references and expressions

## Available Categories

The `references.txt` file includes references for these categories:

- **AI & Technology**: Latest in artificial intelligence and tech innovations
- **Business & Finance**: Technology business news and financial updates
- **Developer Tools**: Programming, tools, and development best practices
- **Data Science & Analytics**: Data science trends and techniques
- **Cybersecurity**: Security news and threat intelligence
- **Cloud & DevOps**: Cloud computing and DevOps practices

## Adding New References

Edit `references.txt` to add new reference sources:

```text
# Your Category Name
https://example-newsletter.com
https://another-reference.com
```

## Output

Generated newsletters are saved in the `output/` directory with language-specific organization:

### English Newsletters (default)
```
output/newsletters/[category]/en/newsletter_[category]_[timestamp]_en.md
```

### French Newsletters
```
output/newsletters/[category]/fr/newsletter_[category]_[timestamp]_fr.md
```

Each newsletter includes:
- Engaging headlines with cultural context
- Well-structured sections
- Category-specific insights
- Professional formatting
- Language-appropriate expressions
- Call-to-action elements

## How It Works

1. **Command Invocation**: User runs `/newsletter "Category" "Language"`
2. **Research Phase**: First agent reads references.txt and analyzes relevant sources with language context
3. **Writing Phase**: Second agent creates original content in target language
4. **Editing Phase**: Third agent polishes content with native-level language quality
5. **Publishing Phase**: Fourth agent saves with language-specific organization

## Agent Activity Tracing

The system automatically traces all activities performed by each sub-agent for transparency and debugging purposes.

### Trace Files Location
Each agent generates its own trace file:
- **Researcher**: `output/logs/agents/researcher/researcher_[category]_[timestamp].txt`
- **Writer**: `output/logs/agents/writer/writer_[category]_[timestamp].txt`
- **Editor**: `output/logs/agents/editor/editor_[category]_[timestamp].txt`
- **Publisher**: `output/logs/agents/publisher/publisher_[category]_[timestamp].txt`

### Trace Contents
- **Simple text format** - Easy to read in any text editor
- **Session information** - Agent type, category, language, duration
- **Activity log** - Chronological list of actions performed with timestamps
- **Decisions made** - Key choices and rationale for each agent
- **Summary statistics** - Performance metrics and quality assessments
- **Issues encountered** - Problems found and how they were resolved

### What Each Agent Traces
- **Researcher**: Sources consulted, searches performed, key findings identified
- **Writer**: Content structure decisions, sections written, cultural adaptations
- **Editor**: Improvements made, formatting changes, **AI hallucination prevention checks**, reliability scoring
- **Publisher**: File operations, metadata generation, publication structure

### Benefits
- **Full transparency** of each agent's methodology and decisions
- **Easy debugging** - Quickly identify where issues occurred in the pipeline
- **Process optimization** - Understand workflow efficiency and bottlenecks
- **Quality tracking** - Monitor agent performance over time
- **Audit trail** - Complete record for verification and compliance

## Benefits

- **Consistency**: Maintains consistent quality across all newsletters
- **Scalability**: Easy to add new categories and references
- **Automation**: Reduces manual effort in newsletter creation
- **Learning**: Continuously improves by analyzing reference patterns
- **Modularity**: Each agent has a specific, focused responsibility
- **Transparency**: Complete audit trail of all research sources

## Requirements

- Claude Code with Task tool support
- Access to web resources (for fetching reference newsletters)
- Write permissions for output directory

## Customization

To customize the newsletter generation process:

1. **Modify References**: Edit `references.txt` to add/remove sources
2. **Adjust Command**: Edit `.claude/project_commands/newsletter.md` to change the workflow
3. **Add Categories**: Simply add new sections to `references.txt`

## Troubleshooting

If the command doesn't work:
1. Ensure the `.claude/project_commands/` directory exists
2. Check that `references.txt` is properly formatted
3. Verify the output directory has write permissions
4. Ensure Claude Code has access to the Task tool

## Future Enhancements

Potential improvements for the system:
- Add email distribution capabilities
- Include analytics and metrics tracking
- Support for multiple output formats (HTML, PDF)
- Scheduled newsletter generation
- Template customization options

## License

This project is provided as-is for use with Claude Code.

## Support

For issues or questions, please ensure:
- Claude Code is up to date
- Project structure matches the documentation
- All required files are in place