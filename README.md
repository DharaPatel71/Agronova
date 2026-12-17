# Agronova
AgroNova is an AI-powered farming assistant developed using Python, Streamlit and Google Gemini. It provides personalised guidance on crop selection, irrigation, soil health, pest management and climate resilience, supported by multilingual assistance, prompt optimisation, safety checks, global testing and user feedback.
# 🌾 AgroNova

### AI-Powered Smart Farming Assistant

\<p align="center">
&#x20; \<strong>Empowering Farmers Through AI. Building a Smarter, Sustainable Future.\</strong>
\</p>

\<p align="center">
&#x20; An intelligent, farmer-focused Generative AI application designed to turn farm-specific information into clear, practical and responsible agricultural recommendations.
\</p>

\<p align="center">   🌱 Crop Intelligence · 💧 Water Conservation · 🧪 Soil Management · 🐛 Pest Awareness · 🌦️ Climate Resilience \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python\&logoColor=white)" alt="Python">   \<img src="[https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?logo=streamlit&logoColor=white](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?logo=streamlit\&logoColor=white)" alt="Streamlit">   \<img src="[https://img.shields.io/badge/Google_Gemini-Generative_AI-4285F4?logo=google&logoColor=white](https://img.shields.io/badge/Google_Gemini-Generative_AI-4285F4?logo=google\&logoColor=white)" alt="Gemini">   \<img src="[https://img.shields.io/badge/Assessment-FA--2-2E8B57](https://img.shields.io/badge/Assessment-FA--2-2E8B57)" alt="FA-2">   \<img src="[https://img.shields.io/badge/Focus-Sustainable_Agriculture-52796F](https://img.shields.io/badge/Focus-Sustainable_Agriculture-52796F)" alt="Sustainable Agriculture"> \</p>

---

## 🌍 1. Project Overview

AgroNova is a Generative AI-powered Smart Farming Assistant developed as part of the **Generative AI – Formative Assessment 2 (FA-2)**.

The application builds upon the concept, research and planning established during FA-1 and converts the original idea into an interactive web-based solution using Python, Streamlit and Google's Gemini API.

AgroNova is designed to assist farmers in making informed decisions by considering important agricultural details such as geographical location, crop selection, growth stage, soil conditions, water availability, farm size, season and individual requirements.

Although its primary focus is on agricultural conditions in **Gujarat, India**, the application also explores farming scenarios in Ghana and Canada to demonstrate how AI-generated advice can adapt to different geographical and agricultural environments.

The overall aim is to make AI-based agricultural guidance more accessible, understandable, practical and responsible.

## ✨ 2. Core Features

| Feature                         | Description                                                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 🌱 Crop Selection               | Suggests suitable crops by considering the farmer's location, soil, season, land size and water availability. |
| 💧 Irrigation Guidance          | Provides water-management strategies, irrigation suggestions and conservation techniques.                     |
| 🧪 Soil Health                  | Offers guidance on soil testing, nutrient management, organic matter and responsible fertiliser use.          |
| 🐛 Pest & Disease Awareness     | Explains possible warning signs, inspection methods and safer pest-management approaches.                     |
| 🌦️ Climate Adaptation          | Suggests sustainable practices for rainfall uncertainty, water shortages and changing weather.                |
| 🌐 Multilingual Support         | Generates agricultural guidance in English, Gujarati, Hindi and French.                                       |
| 🧠 Personalised Recommendations | Uses farmer-provided information to make responses more relevant to individual farming situations.            |
| 💡 AI Reasoning                 | Explains the reasoning behind recommendations instead of presenting suggestions without context.              |
| 🪜 Practical Action Plans       | Organises advice into clear summaries, recommendations, action steps and precautions.                         |
| 🔄 Response Refinement          | Allows users to request simpler explanations or translated responses.                                         |
| 🗂️ Advice History              | Maintains generated recommendations during the active application session.                                    |
| ⭐ User Feedback                 | Collects ratings, optional quality-checklist responses and improvement suggestions.                           |
| 🧪 Validation Lab               | Evaluates AI responses across different locations and compares prompt approaches.                             |
| 📊 Usage Analytics              | Displays application usage, response performance, model information and feedback statistics.                  |

## 🧑‍🌾 3. Application Workflow

AgroNova connects farmer information, structured prompt engineering and Gemini-generated responses through a systematic process.

```mermaid
flowchart TD
    A["👨‍🌾 Farmer Opens AgroNova"] --> B["🏡 Provides Farm Details"]
    B --> C["📍 Location, Crop, Soil & Water Information"]
    C --> D["💬 Chooses an Agricultural Feature"]
    D --> E["🐍 Python Processes Farmer Inputs"]
    E --> F["🤖 Gemini API Generates Recommendations"]
    F --> G["📋 Structured JSON Output"]
    G --> H["🌱 Personalised Agricultural Advice"]
    H --> I["🪜 Action Steps & Safety Considerations"]
    I --> J["⭐ User Feedback"]
    J --> K["📊 Performance & Usage Analysis"]
```

### Information Considered by the Application

The application uses information such as:

- Country, state, region and district.
- Crop being cultivated or considered.
- Current crop growth stage.
- Soil type and condition.
- Available water and electricity.
- Total farm area and measurement unit.
- Current month and agricultural season.
- Farmer priorities and preferences.
- The specific agricultural problem.
- Preferred language for the response.

This context helps Gemini produce recommendations that are more relevant to the farmer's circumstances.

## 🧠 4. Gemini Integration & Prompt Engineering

AgroNova uses Google's Gemini API to generate agricultural recommendations through its Python backend.

The application combines structured prompts, system instructions, response formatting and validation techniques to improve the relevance, consistency and readability of AI-generated information.

### Organised AI Responses

Generated recommendations are organised into seven sections:

1. **Summary:** Presents the main recommendation in a concise manner.
2. **Recommendations:** Explains practical solutions and why they may be appropriate.
3. **Action Steps:** Provides a numbered sequence of suggested actions.
4. **Watch Out:** Highlights possible risks, limitations and precautions.
5. **Assumptions:** Identifies information that the AI has assumed because certain details were unavailable.
6. **Verify With:** Suggests appropriate agricultural experts, authorities or reliable references.
7. **Follow-up Question:** Identifies additional information that could improve the next recommendation.

### Prompt Optimisation Methods

The application uses several prompt-engineering techniques:

- Structured farmer information and contextual inputs.
- Separate prompts for individual agricultural features.
- System instructions for response quality and safety.
- JSON-based response formatting.
- Defined response structures and schemas.
- Controlled temperature and output length.
- JSON parsing and response normalisation.
- Retry mechanisms and model fallback.
- Automatic repair attempts for incorrectly formatted outputs.
- Comparisons between basic and optimised prompts.

These methods help convert general AI-generated text into more structured and understandable agricultural guidance.

## 🧪 5. Testing & Model Validation

AgroNova incorporates a dedicated **Validation Lab** to assess the usefulness, regional relevance and quality of AI-generated recommendations.

Six predefined scenarios explore different agricultural situations across India, Ghana and Canada.

### Regional Testing Scenarios

| Test | Location             | Main Testing Objective                                             |
| ---- | -------------------- | ------------------------------------------------------------------ |
| T1   | Rajkot, India        | Recommendations for crops suitable for limited water availability. |
| T2   | Amreli, India        | Groundnut disease awareness and prevention.                        |
| T3   | Junagadh, India      | Water-efficient irrigation practices.                              |
| T4   | Tamale, Ghana        | Crop selection under delayed rainfall conditions.                  |
| T5   | Saskatchewan, Canada | Soil assessment and fertiliser planning.                           |
| T6   | Ontario, Canada      | Frost preparation and climate adaptation.                          |

### Response Quality Checklist

The generated responses are evaluated against five questions:

1. Does the recommendation consider the geographical location?
2. Is the reasoning logical and relevant?
3. Is the language understandable to a non-specialist?
4. Is the response sufficiently specific rather than overly generic or technical?
5. Does the response avoid potentially misleading or unsafe recommendations?

### Validation Features

The Validation Lab also provides:

- Automated response-quality checks.
- Manual evaluation options.
- Agricultural reference links.
- Comparisons of basic and optimised prompts.
- Temperature-based experiments.
- A validation results table.
- CSV export functionality.

**Validation limitation:** Automated checks identify possible quality issues but cannot independently guarantee the factual accuracy of agricultural advice. Recommendations should also be checked against trusted agricultural references.

## ⭐ 6. Feedback & Application Monitoring

AgroNova includes feedback and monitoring capabilities to help evaluate application performance and identify areas for improvement.

### User Feedback

The application collects:

- User satisfaction ratings.
- Optional response-quality checklist answers.
- Written comments and suggestions.
- Feedback associated with the agricultural feature used.

### Usage Tracking

The monitoring system records information such as:

- Total questions submitted.
- Agricultural features used.
- Region and response language.
- Gemini model information.
- Response generation time.
- API attempts and success status.
- Error categories.
- Response length.
- Quality-checklist results.
- Average user ratings.

### Analytics Dashboard

The dashboard presents information about usage patterns, feature popularity, geographical distribution, response performance and user feedback.

It also provides the ability to export recorded information in CSV format.

**Storage limitation:** Usage information is stored locally by the application. Local files on Streamlit Cloud may reset after application restarts, so permanent monitoring would require an external database or storage solution.

## 🛡️ 7. Responsible AI & Limitations

AgroNova is designed as an agricultural decision-support tool. Its recommendations should complement, rather than replace, professional agricultural knowledge.

The application follows responsible AI practices, including:

- Avoiding definite diagnoses based solely on written descriptions of pests or diseases.
- Presenting possible explanations instead of claiming certainty.
- Encouraging soil testing and regionally appropriate recommendations.
- Prioritising Integrated Pest Management (IPM) and safer farming approaches.
- Avoiding unsupported claims about agricultural income, yields and government subsidies.
- Encouraging verification of fertiliser and pesticide recommendations with product labels and local experts.
- Directing users towards relevant agricultural authorities and trusted weather information.
- Handling API errors without presenting fabricated recommendations.

**Important:** AgroNova cannot physically inspect crops, test soil, measure groundwater or independently verify live weather conditions. Farmers should confirm important decisions with qualified agricultural professionals and reliable local sources.

## 🌱 8. United Nations Sustainable Development Goals

AgroNova supports two relevant Sustainable Development Goals.

### SDG 2 – Zero Hunger

The application promotes informed agricultural decisions through crop selection, soil-health guidance, irrigation planning and pest-management awareness.

### SDG 13 – Climate Action

It encourages water conservation, sustainable farming practices, rainfall preparedness, soil protection and climate-resilient agricultural planning.

## 🌏 9. Regional & Global Relevance

### 🇮🇳 India

AgroNova focuses on agricultural challenges relevant to Gujarat, including water scarcity, irregular electricity availability, changing rainfall patterns, soil management and suitable crop selection.

### 🇬🇭 Ghana

The application explores agricultural scenarios involving crop selection, seasonal rainfall variations and delayed planting in Northern Ghana.

### 🇨🇦 Canada

Its validation scenarios consider soil preparation, fertiliser planning, spring planting and frost-related agricultural challenges.

By testing different geographical contexts, AgroNova demonstrates how AI-generated agricultural recommendations can account for regional differences instead of providing identical advice to every farmer.

## 🛠️ 10. Technologies Used

| Technology        | Application                                     |
| ----------------- | ----------------------------------------------- |
| Python            | Core application logic and backend processing.  |
| Streamlit         | Interactive web interface.                      |
| Google Gemini API | Generative AI and agricultural recommendations. |
| JSON              | Structured response formatting and processing.  |
| Pandas            | Data handling and analysis.                     |
| Matplotlib        | Charts and data visualisation.                  |
| CSV               | Local usage records and data exports.           |
| GitHub            | Source-code management and version control.     |
| Streamlit Cloud   | Application hosting and deployment.             |

## 📦 11. Repository Structure

```text
AgroNova/
│
├── app.py
│   └── Main application
│       Gemini API integration
│       Farmer information interface
│       Prompt engineering
│       Response processing
│       Validation and feedback
│       Usage analytics
│
├── README.md
│   └── Project documentation
│
├── requirements.txt
│   └── Python dependencies
│
├── .gitignore
│   └── Files excluded from version control
│
└── .streamlit/
    └── secrets.toml
        └── Private Gemini API credentials
```

## 📸 12. Application Screenshots & Demonstration

Screenshots or a short demonstration recording can be included to illustrate the application's interface and functionality.

| Application Section              | Evidence                 |
| -------------------------------- | ------------------------ |
| Welcome Screen & Farmer Profile  | Insert actual screenshot |
| Farm Information Form            | Insert actual screenshot |
| Agricultural Feature Selection   | Insert actual screenshot |
| Gemini-Generated Recommendations | Insert actual screenshot |
| Feedback Interface               | Insert actual screenshot |
| Validation Lab                   | Insert actual screenshot |
| Usage Analytics Dashboard        | Insert actual screenshot |

The evidence should demonstrate the application's functionality, user interaction, AI-generated output and overall interface.

## 📚 13. Assessment Details

**Course:** CRS – Artificial Intelligence

**Subject:** Generative AI

**Assessment:** Formative Assessment 2 (FA-2)

**Project Title:** Designing a Smart Farming Assistance Web App using Generative AI

**Development Tools:** Python and Streamlit

**AI Integration:** Google Gemini API

**Project Foundation:** FA-1 Research, Planning and Storyboard

---

## 🌾 Our Vision

> Bringing intelligent agricultural guidance closer to farmers and supporting better decisions for a more sustainable future.

\<p align="center">
&#x20; \<strong>AgroNova 🌱\</strong>\<br>
&#x20; Intelligent Agriculture. Sustainable Progress.
\</p>
