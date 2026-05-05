Instructions:

Copy the main folder onto your computer, I don't care if you do it through a terminal or by cloning.

Create a new folder inside of the folder we already have, rename the new folder to colossal_chats.

Now inside of the main folder, create a .env file. Make sure the actual file type is ENV.

Open the .env file and put the following:

GROQ_API_KEY=your-api-key-here

Replace "your-api-key-here" with the actual groq api key your gonna need to figure out how to get.

To start the chat bot, open colossal.py with VS Code (or some alternative to vs code that you come up with). Open a terminal in that vs code window, and do the following command:
py -m streamlit run colossal.py

It will give you a URL to paste into your browser.
