# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information
- To test your evaluation skills, locate two public data visualizations online, one good and one bad
  - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like!
- For each visualization (good and bad):

  - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.

    ```
    Your answer...
    ```

    GOOD EXAMPLE : https://public.tableau.com/app/profile/european.environment.agency/viz/Emisions/MainAirPollutants

    This chart is very clean and serves one objective: Show the main air pollutants year by year and by sectors.

    The visualization titled “Main Air Pollutants: SO₂ by Country and Sector over Time” effectively communicates patterns emissions across Europe and how emissions have changed over time by sector. The dashboard is well-organized and follows core data visualization principles. It focuses on a single pollutant at a time and lets the viewer explore geographical and temporal trends without overwhelming them.

    The map on the left uses a sequential color scale that clearly indicates relative emission levels across countries. The more emissions a country emitts the darjer the color gets
    The bar chart on the right changes as you click on specific countries. It breaks down emissions by economic sctors. Stacked bars are used effectively here because the chart’s purpose is to show the decline in total emissions over time while also illustrating the changing contribution of sectors.
    Legend is clearly labeld on the right and hovering over each cuntry shows the lastest emission totals in a given country  
    Labels and axes are readable, and there is no excessive decoration or clutter that would distract from the data.

    IMPROVMENTS:
    The bar chart could include trend lines to make the declining pattern even more explicit.
    Minor improvement: reduce the number of categories in the legend by grouping very small sectors into OTHER

  Bad EXAMPLE : https://public.tableau.com/app/profile/peter.rehrmann/viz/strava_activities/mountainpassionstrava

  This dashboard attempts to communicate several aspects of outdoor activity at once, but in doing so creates cognitive overload. The viewer is presented with a scatter plot, a radial chart, a timeline graphic, and multiple paragraphs of text all competing for attention. Without a clear visual hierarchy, the audience does not know where to look first, making the overall message unclear.

  1. too many charts
     The chart has a scatter plot a radail chart, timeline chart, bar plot and text paragraphs which compete forthe readers attention.

  2. The radial chart is rather ard to read, it would be much better to make a simple bar chart with x and y axis

  3. the bar plot is messy. It lacks a Y-axis which would give the reader a better understanding of frecuency. The x axis is a timeline activity chart and also suffers from unnecessary complexity dates are very unclear
  4. The scatterplot showing distance versus duration is difficult to interpret because it includes multiple overplotted points without clear legend emphasis or highlighted patterns.

  IMPROVMENTS:
  To improve this visualization, the creator could simplify the dashboard to focus on
  one clear story. For example, they could separate the visualizations into multiple
  tabs
  Add axis labels and simplified annotations to the timeline chart to make monthly activity trends more interpretable.
  Clearly state the main takeaway at the top of the dashboard to guide interpretation.
  Consider splitting the dashboard into multiple tabs, each emphasizing one story.
  Additionally, replacing the radial chart with a bar plot.

      ```

- Word count should not exceed (as a maximum) 500 words for each visualization (i.e.
  300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes

* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component                                 | Scoring             | Requirement                                                                                                                                                                              |
| ----------------------------------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements                    | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources                                                                       |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:

- Submission Due Date: `23:59 - 10/26/2025`
- The branch name for your repo should be: `assignment-2`
- What to submit for this assignment:
  - This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
- What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
  - Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:

- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
