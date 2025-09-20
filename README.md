# LinkedIn-Post-Generator

This tool is designed to enhance content creation for LinkedIn professionals by analyzing their existing posts and generating new content that matches their unique writing style and voice. 

## Introduction

The LinkedIn-Post-Generator uses advanced AI technology to help content creators maintain consistency in their LinkedIn presence while saving time on content creation. By analyzing past posts, the tool extracts key characteristics such as:

- **Topic preferences and expertise areas**
- **Writing style and tone**
- **Content length patterns**
- **Language style and vocabulary**

Users simply provide their past LinkedIn posts, and the system automatically extracts important metadata. Then, by selecting a topic, preferred length, and language, the tool generates new posts that maintain the user's authentic voice and style.

Perfect for LinkedIn influencers, professionals building their personal brand, content marketers, or anyone looking to maintain an active LinkedIn presence without the time investment of writing every post from scratch.

## Technical Architecture

<img src="resources/Project_architecture.png"/>

1. Stage 1: Collect LinkedIn posts and extract Topic, Language, Length etc. from it.
1. Stage 2: Now use topic, language and length to generate a new post. Some of the past posts related to that specific topic, language and length will be used for few shot learning to guide the LLM about the writing style etc.

## Set-up
1. Clone this repository to your local machine:
   ```commandline
   git clone https://github.com/riyapojage/LinkedIn-Post-Generetor.git
   cd LinkedIn-Post-Generator
   ```

2. Get an API_KEY from Groq: https://console.groq.com/keys
   
3. Create a `.env` file in the project root directory and add your API key:
   ```
   GROQ_API_KEY=your_groq_api_key_here
   ```

4. Install the required dependencies:
   ```commandline
   pip install -r requirements.txt
   ```

5. Run the Streamlit app:
   ```commandline
   streamlit run main.py
   ```


