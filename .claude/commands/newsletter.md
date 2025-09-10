---
description: Generate a professional newsletter for a specified category in English or French
allowed-tools: Task, Read, Write, TodoWrite
---

# Newsletter Generator for **$1**

I'll create a comprehensive newsletter for the **$1** category through a structured 4-phase process.

## Language Selection

**Target Language:** ${2:-English} (English or French)
- If no language specified, defaults to English
- French content will be created with native French expressions and cultural context
- All phases will be conducted in the specified target language

## Phase 1: Research & Analysis

First, I need to analyze references for the "$1" category and generate a comprehensive research report with key topics, trends, and style recommendations. This involves reading references.txt, filtering for relevant sources, identifying trending topics, and extracting insights. All research will be conducted with ${2:-English} language context and cultural considerations.

## Phase 2: Content Creation

Next, I'll create engaging newsletter content for "$1" based on the research findings. This includes developing compelling headlines, structuring content into clear sections, and crafting narratives that provide actionable insights. Content will be written in ${2:-English} with appropriate cultural context and expressions.

## Phase 3: Editorial Enhancement

Then, I'll polish and enhance the newsletter content to optimize formatting, readability, and engagement. This involves improving markdown formatting, ensuring consistency, and maximizing reader engagement while maintaining ${2:-English} language quality and style.

## Phase 4: Publication

Finally, I'll publish the newsletter with proper file naming, directory structure, and metadata generation. The newsletter will be saved with timestamped filenames and complete publication tracking, with language-specific file organization.

---

The final newsletter will be saved to `output/newsletters/[category]/` with complete metadata and publication tracking.

**Usage:**
- `/newsletter "category"` - Generate in English (default)  
- `/newsletter "category" "French"` - Generate in French
- `/newsletter "category" "English"` - Explicitly generate in English