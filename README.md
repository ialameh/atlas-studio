# Skemia

Skemia is a working map of a Salesforce org, built from its source. See how everything connects, what a change will break, and who can access what. Analysis runs on your own machine from source and metadata only.

Skemia is commercial software. This repository holds no downloads at the moment. To evaluate it or buy a licence, contact the owner through [github.com/ialameh](https://github.com/ialameh).

## Requirements

The analysis runs locally and does not connect to a Salesforce org. The optional Studio retrieve uses your own Salesforce CLI and your own login, so install and authenticate `sf` if you want that. Some features send data only when you start them: device pairing, agent upload, report sending, and OpenAI embeddings. Each is off until you use it.

## License

Skemia is proprietary software. Copyright (c) 2026 Issam Alameh. All rights reserved. No licence to use, copy, modify or distribute it is granted by this repository. Use requires a written Skemia Software Licence Agreement or Order Form. Third-party components keep their own licences.
