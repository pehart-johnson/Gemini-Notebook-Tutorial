---
title: "Gemini Notebook Tutorial"
author: "Paige Hart-Johnson"
output:
  html_document:
    toc: true
    toc_float: true
    theme: "flatly"
editor_options:
  chunk_output_type: console
---
**Using Gemini Notebook**

A simple literature-review tutorial

This tutorial shows how to add a research article to Gemini Notebook, ask questions about it, and create a mind map, infographic, and slide deck.

# Setup

Open Gemini Notebook in a desktop browser and sign in with a Google account. A school or work account may require administrator access. No installation, API key, or R/Python package is needed for this example. A free account is sufficient to begin, although generation limits apply. See Google's [access instructions](https://support.google.com/gemininotebook/answer/16164461) and [usage plans](https://support.google.com/gemininotebook/answer/16213268).

# Worked example

Use the same article throughout the example: Sambarey et al. (2024), [Integrative analysis of multimodal patient data identifies personalized predictors of tuberculosis treatment prognosis](https://pmc.ncbi.nlm.nih.gov/articles/PMC10865408/).

## Step 1. Create a notebook

Select **Create notebook** and name it **TB Literature Review**. The screenshots in this tutorial show the title of the Gemini Notebook as **Gemini Notebook Tutorial**. 

**Expected result:** A notebook with Sources, Chat, and Studio panels.

![Gemini Notebook showing the Sources, Chat, and Studio panels.](Step_01_Gemini_Notebook.png)

*Figure 1. Gemini Notebook showing the Sources, Chat, and Studio panels.*

## Step 2. Add the article

Select **Add sources** and import the article using this URL:

https://pmc.ncbi.nlm.nih.gov/articles/PMC10865408/

If the webpage does not import, open the article, download its available PDF, and upload the PDF instead. Use one version of the article. Open the imported source to confirm that its text is available, then select it for the following steps.

**Expected result:** The article title appears in **Sources** and is selected. If other sources are already present, deselect them for this example. See [Google's source instructions](https://support.google.com/gemininotebook/answer/16215270).

![Gemini Notebook showing where the **Add Source** button is located and where to add the source url.](Step_02.1_Add_Source.png)

*Figure 2. Gemini Notebook showing where the **Add Source** button is located and where to add the source url.*

![Gemini Notebook showing the article provided via the url as added and selected in the notebook.](Step_02.2_Article_Added_And_Selected.png)

*Figure 3. Gemini Notebook showing the article provided via the url as added and selected in the notebook.*

## Step 3. Ask for a summary

Paste this prompt into the chat:

> Summarize the selected article in five bullet points: its purpose, data
sources, machine-learning task, main finding, and one limitation. Use
language appropriate for a biology graduate student with introductory
machine-learning knowledge. Include citations to the source.

**Expected result:** A five-point summary with citations. The study's prediction task should be identified as tuberculosis treatment prognosis. Open one citation and compare the response with the original passage. See [Google's chat instructions](https://support.google.com/gemininotebook/answer/16179559).

![Gemini Notebook showing the location of prompt submission.](Step_03.1_Submit_The_Prompt.png)

*Figure 4. Gemini Notebook showing the location of prompt submission.*

![Gemini Notebook showing the initial output from the submitted prompt.](Step_03.2_Initial_Report_1.png)

*Figure 5. Gemini Notebook showing the initial output from the submitted prompt.*

![Gemini Notebook showing the initial output from the submitted prompt.](Step_03.2_Initial_Report_2.png)

*Figure 6. Gemini Notebook showing the initial output from the submitted prompt.*

## Step 4. Create a mind map

Select **Mind Map** in Studio or the **Mind Map** option available in Chat. If a topic field is available, enter:

> Create a mind map of the selected article. Organize it around the study
purpose, data sources, methods, main findings, and limitations. Keep the
labels short and suitable for a biology graduate student.

If no customization field appears, generate the default map. Open the result, expand a branch, and select a node to explore that topic in the chat.

**Expected result:** A branching diagram summarizing the article. The exact layout may vary. See [Google's Mind Map instructions](https://support.google.com/gemininotebook/answer/16212283).

![Gemini Notebook showing where the **Mind Map** option is located.](Step_04.1_Select_Mind_Map.png)

*Figure 7. Gemini Notebook showing where the **Mind Map** option is located.*

![Gemini Notebook showing the **Mind Map** prompt submission process.](Step_04.2_Mind_Map_Prompt_Submission.png)

*Figure 8. Gemini Notebook showing the **Mind Map** prompt submission process.*

![Gemini Notebook showing the location of the **Mind Map** generated from the submitted prompt.](Step_04.3_Location_Of_Generated_Mind_Map.png)

*Figure 9. Gemini Notebook showing the location of the **Mind Map** generated from the submitted prompt.*

![Gemini Notebook showing the unexpanded **Mind Map** window and how to expand it.](Step_04.4_Expand_Mind_Map.png)

*Figure 10. Gemini Notebook showing the unexpanded **Mind Map** window and how to expand it.*

![Gemini Notebook showing the expanded **Mind Map** window with no nodes expanded.](Step_04.5_Mind_Map.png)

*Figure 11. Gemini Notebook showing the expanded **Mind Map** window with no nodes expanded.*

## Step 5. Create an infographic

Select **Infographic** in Studio. Choose a **concise level of detail**, **landscape orientation**, and **Scientific** if available. Enter:

> Create a concise infographic summarizing the selected article. Use three
sections: study purpose, data and analysis, and main findings. Use readable
labels and simple visuals. Include one limitation and identify the article
by author and year. Include only information supported by the source.

**Expected result:** A visual summary of the study. Check its text and labels against the article before using it. See [Google's infographic instructions](https://support.google.com/gemininotebook/answer/16758265).

![Gemini Notebook showing the location of the **Infographic** option.](Step_05.1_Infographic_Option.png)

*Figure 12. Gemini Notebook showing the location of the **Infographic** option.*

![Gemini Notebook showing the **Infographic** creation and prompt submission process.](Step_05.2_Creating_Infographic.png)

*Figure 13. Gemini Notebook showing the **Infographic** creation and prompt submission process.*

![Gemini Notebook showing where to locate the **Infographic** generated from the prompt submission.](Step_05.3_Locate_Generated_Infographic.png)

*Figure 14. Gemini Notebook showing where to locate the **Infographic** generated from the prompt submission.*

![Gemini Notebook showing the **Infographic** generated from the submitted prompt.](Step_05.4_View_Infographic.png)

*Figure 15. Gemini Notebook showing the **Infographic** generated from the submitted prompt.*

## Step 6. Create a slide deck

Select **Slide Deck** in Studio. Choose **Detailed Deck**, **Default length**, and leave **Review slide outline** off. Enter:

> Create a short, four-slide presentation about the selected article for a
biology graduate student. Cover: 1) the research question, 2) the data and
methods, 3) the main findings, and 4) limitations. Use concise text and
clear visuals. Identify the source and avoid unsupported claims.

**Expected result:** A short presentation covering the four requested topics. Review each slide for accuracy. Use the download menu to save the deck. See [Google's slide-deck instructions](https://support.google.com/gemininotebook/answer/16757456).

![Gemini Notebook showing the location of the **Slide Deck** option.](Step_06.1_Locate_Slide_Deck_Option.png)

*Figure 16. Gemini Notebook showing the location of the **Slide Deck** option.*

![Gemini Notebook showing the **Slide Deck** creation and prompt submission process.](Step_06.2_Slide_Deck_Creation.png)

*Figure 17. Gemini Notebook showing the **Slide Deck** creation and prompt submission process.*

![Gemini Notebook showing where to locate the **Slide Deck** generated from the submitted prompt.](Step_06.3_Locate_Generated_Slide_Deck.png)

*Figure 18. Gemini Notebook showing where to locate the **Slide Deck** generated from the submitted prompt.*

![Gemini Notebook showing how to expand the **Slide Deck** viewer window.](Step_06.4_Expand_Slide_Deck_Window.png)

*Figure 19. Gemini Notebook showing how to expand the **Slide Deck** viewer window.*

![Gemini Notebook showing the first slide of the **Slide Deck** generated from the submitted prompt.](Step_06.5_Slide_1_of_4.png)

*Figure 20. Gemini Notebook showing the first slide of the **Slide Deck** generated from the submitted prompt.*

![Gemini Notebook showing the second slide of the **Slide Deck** generated from the submitted prompt.](Step_06.5_Slide_2_of_4.png)

*Figure 21. Gemini Notebook showing the second slide of the **Slide Deck** generated from the submitted prompt.*

![Gemini Notebook showing the third slide of the **Slide Deck** generated from the submitted prompt.](Step_06.5_Slide_3_of_4.png)

*Figure 22. Gemini Notebook showing the third slide of the **Slide Deck** generated from the submitted prompt.*

![Gemini Notebook showing the fourth and last slide of the **Slide Deck** generated from the submitted prompt.](Step_06.5_Slide_4_of_4.png)

*Figure 23. Gemini Notebook showing the fourth and last slide of the **Slide Deck** generated from the submitted prompt.*

## Tips and pitfalls

- **Check the selected sources.** A response or visual may use a different source collection than intended if extra sources remain selected.

- **Be specific about the output.** State the audience, length, and topics to include. Broad prompts can produce crowded visuals or unnecessary detail.

- **Distinguish search results from imported sources.** Sources found through **Deep Research** must be reviewed and imported before they become part of the notebook's source collection.

- **Inspect visual labels.** Read the generated text closely and check the original publication, as labels and other information can be incorrect or malformed.

- **Verify claims even when citations are present.** Confirm that the cited passage supports the statement and that the research task is described correctly.

- **Recheck revised slides.** Google's documentation currently states that source material is not taken into account during slide revisions.

## References

[Google: Access Gemini Notebook](https://support.google.com/gemininotebook/answer/16164461)

[Google: Plans and usage limits](https://support.google.com/gemininotebook/answer/16213268)

[Google: Add or discover sources](https://support.google.com/gemininotebook/answer/16215270)

[Google: Use chat and citations](https://support.google.com/gemininotebook/answer/16179559)

[Google: Use Mind Maps](https://support.google.com/gemininotebook/answer/16212283)

[Google: Generate an Infographic](https://support.google.com/gemininotebook/answer/16758265)

[Google: Generate Slide Decks](https://support.google.com/gemininotebook/answer/16757456)

[Sambarey et al. (2024): Article used in the example](https://pmc.ncbi.nlm.nih.gov/articles/PMC10865408/)
