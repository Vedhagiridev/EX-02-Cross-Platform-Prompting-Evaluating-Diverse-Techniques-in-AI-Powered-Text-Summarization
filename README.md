## EX-02-Cross-Platform Prompting: Evaluating Diverse Prompt Engineering Techniques in AI-Powered Applications

## AIM

To design and evaluate different prompt structures, including Basic Prompting, Role-Based Prompting, Context-Based Prompting, Constraint-Based Prompting, and Output Format Prompting, across multiple AI platforms for text summarization.

The experiment aims to identify how different prompt structures influence the accuracy, coherence, simplicity, speed, and user experience of AI-generated summaries.

---


**Scenario:**

An online educational platform wants to prepare simplified technical learning material about AI-powered smart healthcare systems for undergraduate students.

The platform uses ChatGPT, Gemini, Claude AI, and Microsoft Copilot to summarize a technical article using different prompt structures.

The generated summaries are evaluated based on:

- Accuracy
- Coherence
- Simplicity
- Speed
- User Experience

Below is a complete assignment structure you can use as a reference.

# **1. Scenario Description**

An online educational platform provides simplified technical summaries to undergraduate engineering students. The platform wants to explain how Artificial Intelligence (AI) is transforming healthcare through applications such as disease prediction, medical image analysis, patient monitoring, and virtual health assistants.

To achieve this, different AI platforms are tested using various prompt engineering techniques.

The objective is to identify which prompt structure and AI platform generate the most accurate, understandable, and student-friendly summaries.

## **2. Input Article**

### **Artificial Intelligence in Smart Healthcare**

Artificial Intelligence (AI) is transforming the healthcare industry by helping medical professionals improve diagnosis, treatment, and patient care. AI uses technologies such as machine learning, deep learning, and natural language processing to analyze medical information and support healthcare decisions.

AI-powered healthcare systems can process large amounts of medical data, including patient records, laboratory reports, medical images, and health monitoring information. Machine learning algorithms identify patterns in this data and help predict possible diseases.

One important application of AI is medical image analysis. Deep learning models can examine X-rays, CT scans, and MRI images to identify abnormalities and assist doctors in detecting diseases. These systems support medical professionals but do not completely replace their expertise.

AI is also used in disease prediction and early diagnosis. By analyzing patient history and medical records, AI systems can identify potential health risks and support preventive healthcare.

Another application is remote patient monitoring. Smart wearable devices collect health information such as heart rate, physical activity, and other vital signs. AI analyzes this information and can identify unusual patterns that may require medical attention.

Virtual health assistants and chatbots use natural language processing to understand patient questions and provide basic health information. They can also assist with appointment scheduling and healthcare communication.

AI offers several benefits, including faster data analysis, improved diagnostic support, personalized treatment planning, and efficient healthcare services.

However, AI in healthcare also faces challenges. These include patient data privacy, cybersecurity risks, biased training data, high implementation costs, and the possibility of inaccurate predictions. Human supervision is necessary to ensure safe and responsible use.

In conclusion, Artificial Intelligence plays an important role in developing smart healthcare systems. It supports medical professionals through data analysis, disease prediction, medical image processing, and patient monitoring. Understanding its applications, benefits, and limitations helps students recognize its importance in modern healthcare.

# **3. Prompt Structures Used**

The following five prompt structures are used to test how different instructions influence the generated summaries.

### **1. Basic Prompt**

**Prompt Used:**

```
Summarize the following article about Artificial
Intelligence in smart healthcare in approximately
120 words.

Include the main ideas and preserve the original meaning.
```

**Purpose:** To generate a general summary without additional background information or specific instructions.

### **2. Role-Based Prompt**

**Prompt Used:**

```
Act as a computer science professor explaining
Artificial Intelligence in healthcare to undergraduate
engineering students.

Summarize the following article using simple language
and explain the important concepts clearly.
```

**Purpose:** To evaluate whether assigning an educational role improves the clarity and quality of the summary.

### **3. Context-Based Prompt**

**Prompt Used:**

```
You are preparing revision material for undergraduate
students who are learning about Artificial Intelligence
in healthcare for the first time.

Summarize the article by highlighting its basic concepts,
working process, and real-world applications.
```

**Purpose:** To make the summary relevant to the target audience and their learning objectives.

### **4. Constraint-Based Prompt**

**Prompt Used:**

```
Summarize the following article about AI in healthcare
using these conditions:

- Limit the summary to 100–120 words.
- Use simple English.
- Include the working principle and applications.
- Mention the major benefits and limitations.
- Avoid unnecessary technical details.
- Do not introduce unsupported information.
```

**Purpose:** To control the summary's length, language complexity, and factual accuracy.

### **5. Output Format Prompt**

**Prompt Used:**

```
Summarize the following article using the format below:

Title:
Overview:
Working Principle:
Key Applications:
Benefits:
Limitations:
Conclusion:

Use simple English and keep the summary within
150 words.
```

**Purpose:** To improve the organization, readability, and presentation of the generated summary.

# **4. Cross-Platform AI Evaluation**

For this experiment, use the four AI platforms with different prompt structures.

| AI Platform       | Prompt Structure        |
| ----------------- | ----------------------- |
| ChatGPT           | Basic Prompt            |
| Gemini            | Role-Based Prompt       |
| Claude AI         | Context-Based Prompt    |
| Microsoft Copilot | Constraint-Based Prompt |

**Important:** The following are sample summaries for your assignment. They are illustrative outputs, not verified live responses from the four platforms. Run the prompts on each platform and replace these samples with the actual results if your assignment requires practical testing.

### **1. ChatGPT — Basic Prompt**

**Prompt Used:**

```
Read the article about AI in smart healthcare.

Identify its central message, important concepts,
and major applications.

Write a concise summary suitable for undergraduate
students using approximately 120 words.
```

**Summary Generated:**

> Artificial Intelligence is transforming healthcare by helping medical professionals analyze information and improve patient care. AI uses machine learning and deep learning to process medical records, identify disease patterns, and support diagnosis. It is applied in medical image analysis, disease prediction, remote patient monitoring, and virtual health assistants. Wearable devices collect health information, while AI analyzes it to identify unusual patterns. AI provides benefits such as faster data processing, improved diagnostic support, and personalized treatment planning. However, challenges include data privacy, cybersecurity, implementation costs, and inaccurate predictions. AI supports healthcare professionals but does not replace human medical expertise.

**Evaluation:**

| Criterion       | Observation |
| --------------- | ----------- |
| Accuracy        | Excellent   |
| Coherence       | Excellent   |
| Simplicity      | Excellent   |
| Speed           | Very Fast   |
| User Experience | Excellent   |

### **2. Gemini — Role-Based Prompt**

**Prompt Used:**

```
Act as an Artificial Intelligence instructor.

Explain the main ideas of the article to undergraduate
engineering students using a short and informative summary.

Focus on how AI works in healthcare, why it is useful,
and where it is applied.
```

**Summary Generated:**

> Artificial Intelligence is a technology that helps healthcare professionals make better use of medical information. It analyzes patient records, medical images, and health monitoring data using machine learning and deep learning. AI supports doctors in identifying diseases, predicting health risks, and examining medical scans. Wearable devices collect patient health information, which AI systems analyze to detect unusual changes. Virtual assistants also help patients with basic healthcare information and appointments. AI improves efficiency, supports early diagnosis, and helps develop personalized treatment plans. However, privacy concerns, security risks, and inaccurate predictions remain important challenges. AI works as a supporting tool for doctors in modern healthcare.

**Evaluation:**

| Criterion       | Observation |
| --------------- | ----------- |
| Accuracy        | Excellent   |
| Coherence       | Excellent   |
| Simplicity      | Excellent   |
| Speed           | Fast        |
| User Experience | Very Good   |

### **3. Claude AI — Context-Based Prompt**

**Prompt Used:**

```
You are preparing introductory revision material for
engineering students studying smart healthcare systems.

Summarize the article by connecting the basic principles
of Artificial Intelligence with its practical healthcare
applications.

Make the summary informative, logically organized,
and suitable for quick revision.
```

**Summary Generated:**

> Artificial Intelligence plays an important role in smart healthcare by analyzing medical information and supporting clinical decisions. Machine learning and deep learning systems process patient records, medical images, and monitoring data to identify patterns and possible health risks. AI applications include medical image analysis, early disease prediction, remote patient monitoring, and virtual health assistants. Wearable devices provide continuous health information, while AI helps identify unusual patterns. These technologies improve diagnostic support, healthcare efficiency, and personalized treatment planning. However, data privacy, cybersecurity, biased datasets, and implementation costs create challenges. Human supervision remains essential to ensure reliable and responsible use of AI in healthcare.

**Evaluation:**

| Criterion       | Observation |
| --------------- | ----------- |
| Accuracy        | Excellent   |
| Coherence       | Excellent   |
| Simplicity      | Very Good   |
| Speed           | Moderate    |
| User Experience | Excellent   |

### **4. Microsoft Copilot — Constraint-Based Prompt**

**Prompt Used:**

```
Summarize the AI healthcare article for undergraduate
engineering students.

Use simple English and a maximum of 120 words.

Include:
- Definition of AI in healthcare
- Working principle
- Two applications
- One major benefit
- One limitation

Avoid unnecessary technical terminology.
```

**Summary Generated:**

> Artificial Intelligence in healthcare uses computer systems to analyze medical information and support doctors. It processes patient records and medical images to identify patterns and possible health problems. AI is used in disease prediction and medical image analysis. Wearable devices also help monitor patient health. These applications support faster analysis and improved healthcare services. AI can help doctors identify health risks and plan suitable treatments. However, it faces challenges such as patient data privacy, security risks, and inaccurate predictions. Therefore, AI is a useful supporting technology, but human medical supervision remains important for safe healthcare decisions.

**Evaluation:**

| Criterion       | Observation |
| --------------- | ----------- |
| Accuracy        | Excellent   |
| Coherence       | Very Good   |
| Simplicity      | Excellent   |
| Speed           | Very Fast   |
| User Experience | Very Good   |

# **5. Comparison Table**

The following table compares the four AI platforms based on the sample evaluation.

| AI Platform       | Prompt Structure | Accuracy  | Coherence | Simplicity | Speed     | User Experience |
| ----------------- | ---------------- | --------- | --------- | ---------- | --------- | --------------- |
| ChatGPT           | Basic            | Excellent | Excellent | Excellent  | Very Fast | Excellent       |
| Gemini            | Role-Based       | Excellent | Excellent | Excellent  | Fast      | Very Good       |
| Claude AI         | Context-Based    | Excellent | Excellent | Very Good  | Moderate  | Excellent       |
| Microsoft Copilot | Constraint-Based | Excellent | Very Good | Excellent  | Very Fast | Very Good       |

# **6. Overall Findings**

| AI Platform       | Key Strength                                                      | Limitation                                                      |
| ----------------- | ----------------------------------------------------------------- | --------------------------------------------------------------- |
| ChatGPT           | Produces balanced and readable summaries with important concepts. | May omit some secondary information.                            |
| Gemini            | Explains technical concepts clearly for undergraduate students.   | May provide additional explanations beyond the required length. |
| Claude AI         | Generates logically connected and informative summaries.          | Some technical terms may need simplification.                   |
| Microsoft Copilot | Follows specific instructions and word limits effectively.        | Strict constraints may reduce conceptual depth.                 |

# **7. Conclusion**

The experiment demonstrates how different prompt engineering structures influence the quality of AI-generated summaries. Basic prompts generate general summaries, while role-based prompts improve educational explanations. Context-based prompts make the content more relevant to the target audience, and constraint-based prompts help control length and complexity. Output format prompts improve the organization and readability of information.

The cross-platform evaluation shows that ChatGPT, Gemini, Claude AI, and Microsoft Copilot can all generate useful educational summaries. However, their performance depends on the prompt structure, task requirements, and evaluation criteria.

Therefore, selecting an appropriate prompt structure is important for producing accurate, coherent, simple, and student-friendly educational content.

## **8. How to complete the practical evaluation**

You should follow this process:

1. **Prepare the input article**

   Use the AI in Smart Healthcare article given above.
2. **Test the five prompt structures**

   Run each prompt structure using the same article on your selected AI platform.
3. **Perform cross-platform testing**

   Use ChatGPT, Gemini, Claude AI, and Microsoft Copilot. Assign one prompt structure to each platform as shown above.
4. **Collect the generated outputs**

   Copy the actual summaries and take screenshots of the results.
5. **Evaluate the results**

   Compare accuracy, coherence, simplicity, speed, and user experience using consistent criteria.
6. **Prepare the comparison and conclusion**

   Identify the strengths and limitations of each platform.


---

## RESULT

The experiment demonstrated that different prompt structures influence the quality of AI-generated text summaries. Role-Based and Context-Based Prompting improved educational relevance, while Constraint-Based Prompting controlled length and simplicity. Output Format Prompting enhanced readability and organization. 

---

