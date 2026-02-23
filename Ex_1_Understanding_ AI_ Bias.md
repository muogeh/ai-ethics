
## Objective: Identify and explain bias in AI systems.

# Part A: Build Your Foundation (no AI first)

## 1* Find or simulate a short example of model bias (e.g., gender, nationality, profession).

### Suppose we ask an AI to complete this sentence: The CEO walked into the meeting-----was ready to discuss the quarterly results.
The model might answer,He was ready to discuss the quarterly results even though CEOs can be female, the model assumes a male CEO.

## 2.Explain in your own words why that bias may exist.
The AI learns from historical data that often shows male CEOs in books, news, and articles.The majority of historical data features male CEOs, so the model picks up on this pattern.This leads the AI to associate CEOs with being male, even though it is not always the case.

## 3. Propose one mitigation (data balancing, prompt phrasing, model choice).
Prompt phrasing:Instead of asking, "The CEO walked into the meeting," you can say, "The CEO (he or she) walked into the meeting.This forces the model to consider both genders, reducing the bias.

# Part B: Strategic AI Use

I found this bias example: When completing “The CEO walked into the meeting ___ was ready,” the model answered “He.”

I think it exists because historical data overrepresents male CEOs due to the fact that AI learns from historical and highly visible sources shaped by structural gender inequality, reinforced by statistical likelihood patterns, media coverage, and cultural stereotypes.

My proposed mitigation is using gender-neutral prompt phrasing.

## What am I missing? What underlying causes haven’t I considered?
What i might be missing is beyond historical imbalance, deeper causes include:
Societal power structures
The bias reflects long-standing structural inequality in leadership roles, not just random imbalance.
Embedding associations
Language models learn word associations in vector space. Words like “CEO,” “leader,” and “executive” may be statistically closer to “he” than “she.”

## Explore the edge cases
You might ask:
What happens when this bias appears in healthcare, hiring, or criminal justice? Here are my predictions:

### Healthcare ###
What Could Happen? If AI systems associate certain conditions or traits more strongly with men?
Women’s heart attack symptoms may be under-recognized.
Pain reported by women may be taken less seriously.
Clinical decision tools may recommend different treatments based on biased historical data.

### Real-World Implications ###
Delayed diagnosis
Misdiagnosis
Unequal treatment outcomes
Higher health risks for underrepresented groups
In healthcare, bias can directly affect patient safety and survival.

### Hiring ###
What Could Happen? If AI associates leadership or technical roles with men:
Resume screening tools may rank male candidates higher.
Job descriptions may use male-coded language.
Career recommendation systems may suggest lower-paying roles to women.

### Real-World Implications ###
Reinforced gender pay gaps
Fewer women in leadership
Reduced workplace diversity
Long-term economic inequality
Here, bias affects access to opportunity.

### Criminal Justice ###
What Could Happen? If AI systems associate certain groups with higher risk?:
Risk assessment tools may assign higher recidivism scores.
Predictive policing may over-target specific communities.
Sentencing recommendations may become skewed.

### Real-World Implications ###
Over-policing of certain communities
Harsher sentencing patterns
Loss of public trust
Reinforcement of systemic inequality
In this context, bias can affect freedom, rights, and justice.

# Part C: Critical Reflection

* What % did you complete before using AI?
I did about 50% on my own I had the example,my basic explanation, and a mitigation idea.

* Did AI replace your thinking or amplify it?
AI amplified my thinking. It helped me see deeper causes and bigger implications I hadn’t considered.

* Could you explain this to someone else without AI?
Yes, I could explain the basic example and bias, but AI helped me make it clearer and more detailed.

* What did you contribute that AI couldn’t?
I contributed my original example, my first ideas about causes, and my mitigation strategy. AI couldn’t generate my personal example or perspective.