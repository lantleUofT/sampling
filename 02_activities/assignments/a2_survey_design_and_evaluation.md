# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `2`

Describe the purpose of your survey:
```
The purpose of our survey is to, in a timely manner, gather data on the political opinions of Canadian voters in order to conduct follow up analyses to help us understand what voters want from our party and its leader.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population = all registered Canadian voters
Sampling frame = all registered Canadian voters with a telephone address on file with my political party
Sampling units = Each individual telephone address on file with my political party
Observational units = Each individual respondent
```

Your 5-10 question survey:
```
1. Thinking about the upcoming federal election, which one of the following issues matters most to you when deciding how to vote?"
    Cost of living 
    Healthcare 
    Housing affordability 
    Jobs and the economy 
    Climate and environment 
    Immigration 
    National security 
    Other (specify) 

2. Overall, how favourable or unfavourable is your opinion of my party?"
    Very favourable 
    Somewhat favourable 
    Somewhat unfavourable 
    Very unfavourable 

3. Which one of these qualities matters most to you in a party leader?"
    Is honest and trustworthy 
    Understands the needs of the people 
    Is a strong and decisive leader 
    Has realistic plans for the country 
    Can work with others to get things done

4. How well does the phrase 'has the qualities Canada needs in a leader' describe my parties leader?"
    Very well 
    Somewhat well 
    Not very well 
    Not at all well 

5. If the federal election were held today, on a scale from 0 to 10, how likely are you to vote for my party, where 0 means 'definitely would not' and 10 means 'definitely would'?"

6. What is your age range?
    under 25
    26-30
    31-40
    41-50
    51-60
    60+

7. What is your primary language?
    English
    French
    Other (specify)

8. What provide/territory are you from?

9. What is your gender identity
    male
    female
    Other (specify)

10. write your question here... (optional)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type = Stratified simple random sample

2. Sample size = 16,149

3. Target population = All people aged 15+ in Canada

4. Sampling frame = All people aged 15+ with a phone number linked to their address whose data was available to statistics Canada

5. Survey mode(s) = electronically as a self-completed questionnaire as well as via computer assisted telephone interviews

6. Timeline = September 2018 to December 2018 (4 months)

7. Response rate = 41.9%

8. Weights = 1909.90271843 per 1 respondent

9. Data processing = Output of surveys was transferred to Ottowa. Write in answers were coded into categories. Then derived variables were created by collapsing or combining questionnaire items. 

10. Cleaning, imputation, etc = Some item-non responses had imputed values calculated (although some were handled via a non-response code). Specifically for the GVP donor imputation were used to fill in missing data for some item and partial non-responses. For cleaing all out of scope, duplicate and complete non-response records were removed using a "on-path" top-down flow editing strategy

11. Sources of error = data is subject to both sampling and non-sampling error. For sampling error telephone numbers belonging to the same valid address were grouped together on the survey frame. However, for a few cases, the grouping of those telephone numbers might be erroneous (i.e., all the telephone numbers grouped together do not belong to the same household). They provide guidelines for calculating and interpreting sampling error but not actual statistics. Random non-sampling error may include Interviewers may misunderstand instructions, respondents may make errors in answering questions, the answers may be incorrectly entered into the EQ system, errors due to the effect of non-response and errors may be introduced in the processing and tabulation of the data. 

12. Limitations, known biases, etc = The survey excludes people in all the territories which limits the frame coverage. The design used stratfied sampling but the sampling fractions significantly differed between strata which means variances can have practically no meaning due to the large weights used. Confirmed non-volunteers were dropped and this proportion varied significantly between provinces meaning analyses on non-volunteering cannot be conducted. The weighted income distribution was skewed towards the higher end meaning the survey mostly captures higher income people. Non-responde bias (only 41.9% response rate). There are large imputation percentages for some variables (for example additional donoation = 56.1% imputed) which can reduce variability and amplify bias. There are other non-sampling errors discussed above in sources of error.

13. Link to documentation and any additional sources used = https://www150.statcan.gc.ca/n1/pub/45-25-0001/cat5/c33_2018.zip
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
