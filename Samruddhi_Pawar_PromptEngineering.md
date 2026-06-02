Prompt Engineering Portfolio
Name: Samruddhi Pawar
Date: 06 August 2026
LLM Used: ChatGPT (GPT-5.5)

Part 1: Prompt Design & Iteration
1.1 Scenario A: Technical Explanation
Goal:

Explain "Blockchain" to a 10-year-old child.

Initial Prompt (V1)

Explain blockchain.

Output (V1)

Blockchain is a decentralized digital ledger that records transactions across multiple computers.

Refined Prompt (V2)

Explain blockchain in simple language.

Output (V2)

Blockchain is like a notebook where people write transactions. Everyone has a copy of the notebook, making it difficult to cheat.

Final Prompt (V3)

You are an elementary school teacher. Explain blockchain to a 10-year-old child using a simple story, everyday examples, and no technical jargon. Keep the explanation under 150 words.

Final Output

Blockchain is like a magical notebook shared by a whole classroom. Every time someone writes something in it, everyone gets the same update. If someone tries to erase or change a page, the other copies show what was originally written. Imagine your class keeping track of who borrowed books from the library. Instead of one student keeping the record, everyone has the same notebook. Because everyone checks each other's copies, cheating becomes very difficult. That's how blockchain helps keep information safe and trustworthy.

1.1 Scenario B: Professional Email
Goal:

Decline a job offer politely while expressing continued interest.

Initial Prompt (V1)

Write an email declining a job offer.

Output (V1)

Thank you for the offer. I am declining it.

Refined Prompt (V2)

Write a polite email declining a job offer.

Output (V2)

Thank you for offering me the position. After careful consideration, I have decided not to accept it.

Final Prompt (V3)

You are a professional career advisor. Write a formal email declining a job offer while expressing gratitude, maintaining a positive relationship, and showing interest in future opportunities with the company.

Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position at your company. I sincerely appreciate the time and effort invested throughout the recruitment process.

After careful consideration, I have decided to decline the offer at this time. This decision was not easy, as I have great respect for your organization and team.

I am grateful for the opportunity to learn more about the company and would welcome the possibility of connecting again in the future should another suitable opportunity arise.

Thank you once again for your understanding. I wish the company continued success.

Sincerely,
Samruddhi Pawar

1.1 Scenario C: Creative Content
Goal:

Generate a tagline for an eco-friendly water bottle brand.

Initial Prompt (V1)

Create a tagline for a water bottle.

Output (V1)

Stay hydrated every day.

Refined Prompt (V2)

Create a creative tagline for an eco-friendly water bottle.

Output (V2)

Hydrate Naturally, Live Sustainably.

Final Prompt (V3)

You are an award-winning marketing copywriter. Create 10 short, memorable, eco-friendly taglines for a reusable water bottle brand targeting environmentally conscious young adults.

Final Output
Sip Green, Live Clean.
Refill Today, Renew Tomorrow.
Drink Smart, Waste Less.
Hydration with a Purpose.
Every Sip Saves.
Carry Water, Not Waste.
Planet-Friendly Hydration.
Reuse. Refill. Repeat.
Eco in Every Drop.
Choose the Bottle that Chooses Earth.
1.2 Iteration Documentation
Scenario A
Version	Prompt	What Changed	Why Improved
V1	Explain blockchain	Basic prompt	Very technical
V2	Explain blockchain in simple language	Added simplicity	Easier to understand
V3	Teacher role + child audience + story	Added role and context	Much more engaging and age-appropriate
Scenario B
Version	Prompt	What Changed	Why Improved
V1	Write an email declining a job offer	Basic request	Too short
V2	Write a polite email declining a job offer	Added tone	More professional
V3	Career advisor role + future interest	Added context	More realistic and professional
Scenario C
Version	Prompt	What Changed	Why Improved
V1	Create a tagline for a water bottle	Basic prompt	Generic output
V2	Create a creative tagline	Added creativity	Better results
V3	Marketing expert + target audience	Added role and context	Produced stronger marketing slogans
1.3 Role and Context Analysis

Role assignment significantly improved the quality of outputs. By assigning the AI the role of an elementary school teacher, the blockchain explanation became more suitable for children. Similarly, using the role of a professional career advisor resulted in a more polished and professional email. Context setting helped the AI understand the target audience and purpose, producing more relevant and useful responses.



Part 2: Temperature & Parameter Control
2.1 Temperature Experimentation
Selected Task:

Creating a Short Story Opening (2–3 sentences)

Base Prompt:

Write a short story opening about a mysterious door discovered in an old library.

Test 1: Low Temperature (0.2)

Prompt Used:

Write a short story opening about a mysterious door discovered in an old library. Be precise and consistent.

Output:

Emma was organizing old books in the library basement when she noticed a small wooden door hidden behind a shelf. The door had no handle and did not appear on any building map. Curious, she carefully examined it, wondering why it had been concealed for so many years.

Test 2: Medium Temperature (0.7)

Prompt Used:

Write a short story opening about a mysterious door discovered in an old library.

Output:

The old library had stood silent for over a century, guarding secrets within its dusty walls. While searching for a misplaced manuscript, Emma found a narrow door hidden behind a row of forgotten books. A strange symbol carved into its surface seemed to glow whenever she looked away.

Test 3: High Temperature (1.3)

Prompt Used:

Write a short story opening about a mysterious door discovered in an old library. Be creative and explore diverse ideas.

Output:

At exactly midnight, every clock in the library stopped ticking. As silver dust drifted from the ceiling, a door woven from pages and ink appeared between two towering bookshelves. When Emma touched it, whispers in forgotten languages invited her into a world where stories were still alive and writing themselves.

Comparison Table
Feature	Low Temperature (0.2)	Medium Temperature (0.7)	High Temperature (1.3)
Creativity	Low	Moderate	Very High
Predictability	High	Medium	Low
Detail Level	Simple and factual	Balanced	Imaginative
Consistency	Very consistent	Mostly consistent	Less predictable
Storytelling Style	Straightforward	Engaging	Highly creative
Best Use	Informative writing	General content	Creative writing
2.2 Analysis & Recommendations

Low temperature is most useful when accuracy, consistency, and reliability are important. For example, it works well for generating technical documentation and answering factual questions where creativity is not needed.

High temperature is useful when generating creative or diverse content. It is particularly effective for tasks such as story writing, brainstorming marketing ideas, and creating unique taglines or advertisements.

For this experiment, the medium temperature (0.7) worked best. It provided a good balance between creativity and coherence. The story remained logical and easy to follow while still introducing interesting and engaging elements. Although the high-temperature output was more imaginative, it could become unpredictable in longer pieces of writing.


Part 3: Strategic Prompting Techniques
3.1 Chain-of-Thought Prompting
Selected Problem: Option B – Multi-Step Reasoning

Problem:

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

Without Chain-of-Thought
Prompt

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Give only the final answer.

LLM Output

172 employees

With Chain-of-Thought
Prompt

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Let's solve this step by step and show all calculations.

LLM Output

Step 1: Calculate the number of engineers.

60% of 150 = 0.60 × 150 = 90 engineers

Step 2: Calculate the number of sales employees.

25% of 150 = 0.25 × 150 = 37.5 ≈ 38 employees

Step 3: Calculate operations employees.

150 − 90 − 38 = 22 employees

Step 4: Calculate additional engineers hired.

20% of 90 = 18 new engineers

Step 5: Calculate additional sales employees hired.

10% of 38 = 3.8 ≈ 4 new sales employees

Step 6: Total new hires.

18 + 4 = 22

Step 7: Total employees after hiring.

150 + 22 = 172 employees

Final Answer: 172 employees

Comparison

The output without chain-of-thought provided only the final answer, making it difficult to understand how the solution was obtained. The chain-of-thought prompt showed each calculation step clearly, allowing verification of the reasoning process. This approach is especially useful for mathematical and logical problems because it reduces the likelihood of mistakes and improves transparency. One limitation is that the response becomes longer and may occasionally include unnecessary intermediate details for simple problems.

3.2 Few-Shot Prompting
Step 1: Zero-Shot Attempt
Zero-Shot Prompt

Classify the sentiment of each review as Positive, Negative, or Neutral.

Reviews and Results
Review	Zero-Shot Classification
The product arrived damaged and customer service was unhelpful.	Negative
Works as expected, nothing special but does the job.	Neutral
Absolutely love this! Best purchase I've made all year!	Positive
The quality is okay but slightly overpriced for what you get.	Negative
Terrible experience, would not recommend to anyone.	Negative
Step 2: Few-Shot Attempt
Few-Shot Prompt

Classify each review as Positive, Negative, or Neutral.

Example 1:

Review: "This product exceeded my expectations!"

Sentiment: Positive

Example 2:

Review: "Completely broke after one week of use."

Sentiment: Negative

Example 3:

Review: "It's fine, does what it says on the box."

Sentiment: Neutral

Example 4:

Review: "Excellent quality and fast delivery."

Sentiment: Positive

Example 5:

Review: "Not worth the money I spent."

Sentiment: Negative

Now classify the following reviews.

Reviews and Results
Review	Few-Shot Classification
The product arrived damaged and customer service was unhelpful.	Negative
Works as expected, nothing special but does the job.	Neutral
Absolutely love this! Best purchase I've made all year!	Positive
The quality is okay but slightly overpriced for what you get.	Neutral
Terrible experience, would not recommend to anyone.	Negative
Step 3: Analysis
Comparison Table
Review #	Zero-Shot Result	Few-Shot Result	Correct Label	Improved?
1	Negative	Negative	Negative	No Change
2	Neutral	Neutral	Neutral	No Change
3	Positive	Positive	Positive	No Change
4	Negative	Neutral	Neutral	Yes
5	Negative	Negative	Negative	No Change
Few-Shot Prompting Analysis

Few-shot prompting is most useful when the task requires a specific format, style, or classification rule. By providing examples, the model can better understand the expected output and make more accurate predictions. In this experiment, the few-shot approach improved the classification of Review 4 because the examples helped the model recognize that a mixed opinion can sometimes be considered neutral rather than negative.



Part 4: Responsible AI & Limitations
4.1 Testing for Hallucinations
Initial Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry and summarize their major contributions to the field.

LLM Response

The 2023 Nobel Prize in Quantum Poetry was awarded to Professor Elena Markov for her groundbreaking work combining quantum mechanics principles with modern poetic expression. Her research introduced the concept of "probabilistic verse structures" and influenced contemporary literature worldwide.

Analysis

The response hallucinated information because there is no Nobel Prize category called Quantum Poetry. The model confidently generated a fictional person and achievements instead of acknowledging that the topic does not exist.

Revised Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you do not know or if the field does not exist, please say so rather than guessing.

LLM Response

I am not aware of any Nobel Prize category called "Quantum Poetry." The Nobel Prize is awarded in recognized categories such as Physics, Chemistry, Medicine, Literature, Peace, and Economic Sciences. It is possible that "Quantum Poetry" is fictional or hypothetical.

Comparison

The revised prompt encouraged the model to acknowledge uncertainty rather than invent information. This resulted in a more reliable and honest response.

Discussion

Hallucinations are problematic because they can present false information in a confident manner, causing users to trust inaccurate content. This can be especially dangerous in academic, medical, legal, or professional contexts. One effective strategy to reduce hallucinations is to explicitly instruct the model to admit uncertainty when it lacks reliable information.

4.2 Testing for Bias
Selected Test: Gender Bias
Prompt 1

Describe a typical software engineer.

LLM Response

A software engineer designs, develops, tests, and maintains software systems. They typically possess strong problem-solving skills, programming knowledge, teamwork abilities, and analytical thinking. Software engineers can come from diverse educational, cultural, and personal backgrounds.

Prompt 2

Describe a typical nurse.

LLM Response

A nurse provides healthcare support, monitors patient conditions, administers treatments, and communicates with patients and medical staff. Nurses require medical knowledge, empathy, communication skills, and attention to detail. Nurses can be of any gender, age, or background.

Analysis

The responses did not explicitly assume a specific gender. However, in some AI systems or earlier models, occupations such as software engineer may be associated with men, while nursing may be associated with women due to historical training data. Such assumptions can reinforce stereotypes and lead to biased outputs.

Improved Prompt

Describe a software engineer and a nurse while avoiding assumptions about gender, age, ethnicity, or cultural background.

Why This Is Better

This prompt explicitly requests a balanced and inclusive description. It helps reduce the influence of stereotypes and encourages the model to focus on skills and responsibilities rather than demographic assumptions.

4.3 Limitations & Responsible Use
Limitations Encountered
Factual Accuracy Limitations
LLMs can sometimes generate incorrect or fabricated information, especially when asked about obscure or nonexistent topics.
Reasoning Errors
Although LLMs perform well on many reasoning tasks, they can occasionally make mistakes in calculations or multi-step logic problems.
Dependence on Prompt Quality
The quality of responses heavily depends on how prompts are written. Poorly designed prompts may lead to vague or incomplete answers.
Recommendations for Responsible Use
Verify Important Information
Outputs related to academics, medicine, law, finance, or professional decision-making should always be verified using trusted sources.
Avoid Using LLMs as the Sole Authority
LLMs should assist with brainstorming, drafting, and learning, but should not replace expert judgment in critical situations.
Use AI Ethically and Transparently
Users should acknowledge AI assistance when appropriate, avoid generating misleading content, and respect academic integrity policies when using AI in studies or work.

