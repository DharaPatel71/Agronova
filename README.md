# Agronova
AgroNova is an AI-powered farming assistant developed using Python, Streamlit and Google Gemini. It provides personalised guidance on crop selection, irrigation, soil health, pest management and climate resilience, supported by multilingual assistance, prompt optimisation, safety checks, global testing and user feedback.


# 🌾 AgroNova
### AI-Powered Smart Farming Assistant

<p align="center">

**🌱 Empowering Farmers Through AI for a Smarter and More Sustainable Future.**

</p>

---

## 🌍 1. Project Overview

AgroNova is an AI-powered farming assistant developed using **Python, Streamlit and Google's Gemini API**. It was created as part of the **Generative AI – Formative Assessment 2 (FA-2)**.

The application helps farmers make better farming decisions by providing guidance on crop selection, irrigation, soil health, pest management and climate-related challenges.

It uses information such as the farmer's location, crop type, soil condition, water availability, farm size and season to generate personalised recommendations.

AgroNova mainly focuses on agricultural conditions in **Gujarat, India**, while also testing farming situations in Ghana and Canada to explore how AI recommendations can be adapted to different regions.

The main goal is to make agricultural information easier to understand and more useful for farmers.

---

## 🚀 2. Live Application

**Try AgroNova:** Access the live application using the link below.

🔗 **Live Streamlit App:** [(https://agronovaapppy-x9z8pmilcuaslcm4eirgxf.streamlit.app/)]]
Explore AgroNova's AI-powered farming assistance and personalised agricultural recommendations.

---
## 🎥 3. Project Demonstration & Screen Recording

Watch the screen recording to explore AgroNova's features, interface and working process.

📹 **Canva Screen Recording:** [Watch the Project Demonstration]([PASTE_YOUR_CANVA_LINK_HERE](https://canva.link/h7bm0vjdp3npgbx))

The recording demonstrates the application's workflow, Gemini integration and key features.


## ✨ 4. Core Features

| Feature | Description |
|---|---|
| 🌱 Crop Selection | Suggests suitable crops based on location, soil, season and water availability. |
| 💧 Irrigation Guidance | Provides suggestions for better water management and conservation. |
| 🧪 Soil Health | Gives advice on soil testing, nutrients and fertiliser management. |
| 🐛 Pest and Disease Awareness | Explains possible pest and disease symptoms and prevention methods. |
| 🌦️ Climate Adaptation | Suggests ways to prepare for changing weather and rainfall conditions. |
| 🌐 Multilingual Support | Provides responses in English, Gujarati, Hindi and French. |
| 🎯 Personalised Advice | Uses farmer-provided details to generate relevant recommendations. |
| 🧠 AI Reasoning | Explains why particular recommendations may be suitable. |
| 📋 Action Plans | Organises suggestions into simple and practical steps. |
| 🔄 Response Refinement | Allows users to simplify or translate responses. |
| 🗂️ Advice History | Maintains generated recommendations during the active session. |
| ⭐ User Feedback | Collects ratings and suggestions to improve the application. |
| 🧪 Validation Lab | Tests AI responses across different regions and farming situations. |
| 📊 Usage Analytics | Tracks application usage, response performance and feedback. |

## 🔄 5. Application Workflow

AgroNova follows a step-by-step process to convert farmer information into useful agricultural recommendations.

1. 👨‍🌾 The farmer opens the AgroNova application.
2. 🏡 The farmer enters details about their farm.
3. 📍 Information such as location, crop, soil and water availability is collected.
4. 💬 The farmer selects an agricultural feature.
5. 🐍 Python processes the information and prepares the prompt.
6. 🤖 The Gemini API generates a response.
7. 📋 The application organises the response into a structured format.
8. 🌱 The farmer receives personalised recommendations and action steps.
9. ⭐ Feedback is collected to evaluate the response.

### 📝 Information Collected

- 📍 Country, state and district.
- 🌾 Crop type and growth stage.
- 🧪 Soil type and condition.
- 💧 Water and electricity availability.
- 📏 Farm size and measurement unit.
- 🌤️ Current month and season.
- 🎯 Farmer's requirements and preferences.
- ⚠️ Specific farming problems.
- 🌐 Preferred response language.

## 🧠 6. Gemini API Integration and Prompt Engineering

AgroNova uses Google's Gemini API to generate agricultural recommendations.

Python connects the application to Gemini and sends the farmer's information through carefully structured prompts. This helps the AI understand the farming situation and provide more relevant responses.

### 📋 Response Structure

The AI-generated responses are divided into seven sections:

1. **Summary:** A short explanation of the main recommendation.
2. **Recommendations:** Suggested solutions with explanations.
3. **Action Steps:** Practical steps the farmer can follow.
4. **Watch Out:** Possible risks and precautions.
5. **Assumptions:** Information the AI has assumed due to missing details.
6. **Verify With:** Experts or reliable sources that can confirm the advice.
7. **Follow-up Question:** Additional information that could improve future recommendations.

### ⚙️ Prompt Engineering Techniques

The application uses:

- Structured farmer information.
- Separate prompts for different agricultural features.
- System instructions to guide AI responses.
- JSON-based response formatting.
- Defined response structures.
- Controlled temperature and output length.
- JSON parsing and response correction.
- Retry mechanisms for failed responses.
- Model fallback options.
- Comparison between basic and optimised prompts.

These techniques help make AI responses more organised, understandable and relevant to the farmer.

## 🧪 7. Testing and Model Validation

AgroNova includes a dedicated **Validation Lab** to test the quality and usefulness of AI-generated recommendations.

Six testing scenarios cover different farming conditions in India, Ghana and Canada.

### 🌏 Regional Testing Scenarios

| Test | Location | Testing Objective |
|---|---|---|
| T1 | 🇮🇳 Rajkot, India | Selecting crops suitable for limited water availability. |
| T2 | 🇮🇳 Amreli, India | Groundnut disease awareness and prevention. |
| T3 | 🇮🇳 Junagadh, India | Water-efficient irrigation methods. |
| T4 | 🇬🇭 Tamale, Ghana | Crop selection during delayed rainfall. |
| T5 | 🇨🇦 Saskatchewan, Canada | Soil assessment and fertiliser planning. |
| T6 | 🇨🇦 Ontario, Canada | Frost preparation and climate adaptation. |

### ✅ Response Quality Checklist

Each response is evaluated using five questions:

1. Does the response consider the geographical location?
2. Is the reasoning relevant and logical?
3. Is the language easy to understand?
4. Are the recommendations specific and useful?
5. Does the response avoid misleading or unsafe suggestions?

### 🔍 Validation Features

- Automated response checks.
- Manual response evaluation.
- Agricultural reference suggestions.
- Comparison of basic and optimised prompts.
- Temperature-based testing.
- Validation results table.
- CSV export option.

**⚠️ Limitation:** Automated checks can identify possible issues but cannot guarantee that every recommendation is factually correct. Important farming decisions should be verified using reliable agricultural sources.

## ⭐ 8. User Feedback and Application Monitoring

AgroNova includes feedback and monitoring features to understand how the application performs and where improvements are needed.

### 💬 User Feedback

The application collects:

- User satisfaction ratings.
- Response quality checklist answers.
- Written suggestions and comments.
- Feedback about the agricultural feature used.

### 📊 Usage Tracking

The application records information such as:

- Total questions submitted.
- Most frequently used features.
- User location and response language.
- Gemini model information.
- Response generation time.
- API attempts and success status.
- Errors during response generation.
- Response length.
- User ratings.

### 📈 Analytics Dashboard

The dashboard displays application usage, popular features, geographical distribution, response performance and user feedback.

It also allows users to export recorded information in CSV format.

**⚠️ Storage Limitation:** Application data is stored locally. Files on Streamlit Cloud may reset after application restarts, so permanent data storage would require an external database.

## 🛡️ 9. Responsible AI and Limitations

AgroNova is designed to support farmers in making decisions. It is not intended to replace agricultural experts.

The application follows responsible AI practices by:

- Avoiding definite diagnoses based only on written descriptions.
- Presenting possible explanations instead of claiming certainty.
- Encouraging soil testing before making important decisions.
- Promoting Integrated Pest Management (IPM).
- Avoiding unsupported claims about income and crop yields.
- Encouraging verification of fertiliser and pesticide advice.
- Recommending consultation with local agricultural experts.
- Handling API errors without generating false recommendations.

**⚠️ Important:** AgroNova cannot physically inspect crops, test soil or independently verify live weather conditions. Farmers should confirm important recommendations with qualified agricultural professionals.

## 🌱 10. Sustainable Development Goals

AgroNova contributes to two United Nations Sustainable Development Goals.

### 🎯 SDG 2 – Zero Hunger

The application supports better agricultural decisions through crop selection, soil management, irrigation guidance and pest awareness.

### 🌍 SDG 13 – Climate Action

It encourages water conservation, sustainable farming methods, rainfall preparedness and climate-resilient agricultural practices.

## 🌏 11. Regional and Global Relevance

### 🇮🇳 India

AgroNova focuses on agricultural challenges in Gujarat, including water scarcity, irregular electricity availability, changing rainfall patterns, soil management and crop selection.

### 🇬🇭 Ghana

The application explores crop selection, seasonal rainfall changes and delayed planting in Northern Ghana.

### 🇨🇦 Canada

Testing scenarios include soil preparation, fertiliser planning, spring planting and frost-related agricultural challenges.

These regional tests help demonstrate how AI recommendations can change according to different geographical and farming conditions.

## 🛠️ 12. Technologies Used

| Technology | Purpose |
|---|---|
| 🐍 Python | Main application logic and backend processing. |
| 🎨 Streamlit | Creating the interactive web application. |
| 🤖 Google Gemini API | Generating AI-powered agricultural recommendations. |
| 📋 JSON | Organising and processing AI responses. |
| 🐼 Pandas | Handling and analysing data. |
| 📊 Matplotlib | Creating charts and visualisations. |
| 📁 CSV | Storing and exporting application data. |
| 💻 GitHub | Managing and maintaining source code. |
| ☁️ Streamlit Cloud | Hosting and deploying the application. |

## 📂 13. Project Folder Structure

```text
AgroNova/
│
├── app.py
├── README.md
├── requirements.txt
├── .gitignore
│
└── .streamlit/
    └── secrets.toml
```

- **app.py:** Contains the main application, Gemini integration, farmer input forms, prompt engineering, response processing, validation, feedback and analytics.
- **README.md:** Contains project documentation.
- **requirements.txt:** Contains the Python libraries required to run the application.
- **.gitignore:** Specifies files excluded from GitHub.
- **secrets.toml:** Stores private Gemini API credentials.

## 📸 14. Application Demonstration

The application can be demonstrated through screenshots showing:

- 🏡 Welcome screen and farmer profile.
- 📝 Farm information form.
- 🌾 Agricultural feature selection.
- 🤖 Gemini-generated recommendations.
- ⭐ Feedback section.
- 🧪 Validation Lab.
- 📊 Usage Analytics Dashboard.

These screenshots help demonstrate the application's interface, features and working process.

## 🎓 15. Assessment Details

**Course:** CRS – Artificial Intelligence

**Subject:** Generative AI

**Assessment:** Formative Assessment 2 (FA-2)

**Project Title:** Designing a Smart Farming Assistance Web App using Generative AI

**👥 Team Members:**
- Dhara Patel
- Heer Patel

**Development Tools:** Python and Streamlit

**AI Integration:** Google Gemini API

**Project Foundation:** FA-1 Research, Planning and Storyboard

---

## 🌾 Our Vision

> Bringing intelligent agricultural guidance closer to farmers and supporting better decisions for a sustainable future.

<p align="center">

**🌱 AgroNova**

*Intelligent Agriculture. Sustainable Progress.*

</p>
</p>
