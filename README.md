# Gbux AI Core

Original starter phrases and replies for a Discord chatbot. The dataset is dedicated to the public domain under CC0 1.0 Universal (https://creativecommons.org/publicdomain/zero/1.0/).

Edit dataset.json on main. Keep version 1 and use unique positive integer IDs, descriptive intents, language and category names, and nonempty lists of inputs and responses. Each normalized phrase must be unique. Limit inputs to 200 characters and replies to 800 characters. Use original or CC0 material only. Never add chat logs, identifiers, tokens or personal data.

The bot checks the file at startup and every six hours. It hashes the downloaded bytes and atomically replaces its local SQLite index only after validation. Personal corrections take priority. The bundled chatbot remains available offline.
