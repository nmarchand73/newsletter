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
- **Website Access Logging**: Complete audit trail of all research sources with timestamps and status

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
│   └── logs/                   # System logs and research audit trails
│       ├── research/           # Website access logs from research agent
│       └── publication_*.json  # Publication tracking logs
└── README.md                    # This file
```

## Sub-Agent Workflow

1. **Researcher Agent**: Analyzes reference newsletters for patterns and insights + logs all website access
2. **Writer Agent**: Creates original content based on research in target language
3. **Editor Agent**: Polishes and formats the content with cultural context
4. **Publisher Agent**: Saves and organizes the final output with language-specific structure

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

## Research Logging

The system automatically logs all website access during research phases for transparency and audit purposes.

### Log Location
Research logs are saved to: `output/logs/research/research_[category]_[timestamp]_website_log.txt`

### Log Contents
- **Structured text format** - Easy to read in any text editor
- **Session information** - Category, language, duration, timestamps
- **Website accesses** - Complete chronological list with status indicators
- **Quality ratings** - Visual scores (High/Medium/Low) with detailed notes
- **Session summary** - Statistics, quality breakdown, key findings
- **Recommendations** - Actionable insights for future research

### Log Format Features
- **Visual status indicators** - ✅ SUCCESS, ❌ FAILED, ⏱️ TIMEOUT
- **Quality scoring** - Numerical ratings (1-10) with descriptive labels
- **Detailed notes** - Context and value assessment for each source
- **Chronological timeline** - Precise timestamps for each access
- **Summary statistics** - Success rates, quality breakdown, recommendations

### Benefits
- **Human-readable format** - No JSON parsing needed, open in any text editor
- **Full transparency** of research methodology
- **Audit trail** for source verification
- **Quality tracking** of research sources over time
- **Performance metrics** for research efficiency
- **Easy debugging** - Quickly identify failed sources and issues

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