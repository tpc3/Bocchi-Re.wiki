# Bocchi-Re

Bocchi-Re is a bot that enables the use of the OpenAI API on Discord.  
To use the bot, you need tokens for both the Discord bot API and the OpenAI API.

## Command Prefix

Please interpret commands with the prefix at the beginning (default is `b.`).  
When the command names listed below are entered following the prefix, those commands will be executed.

### ping

You can check if the bot is operational.

### help

A link to this help page will be displayed.

### chat

You can use OpenAI's text generation AI.

#### Parameters

Please insert a space between the command and the text.

- `-m <string>`  
  You can specify the model.  
  Currently available models include:
  - gpt-4-32k-0613
  - gpt-4-32k-0314
  - gpt-4-32k
  - gpt-4-0613
  - gpt-4-0314
  - gpt-4-1106-preview
  - gpt-4-vision-preview
  - gpt-4
  - gpt-3.5-turbo-1106
  - gpt-4.5-turbo-0613
  - gpt-3.5-turbo-0301
  - gpt-3.5-turbo-16k
  - gpt-3.5-turbo-16k-0613
  - gpt-3.5-turbo
- `-f <string>`  
  Equips a social filter to return positive words.  
  When used in a reply, it makes the words in the reply more positive.
- `-s <string>`  
  You can set a system message.  
  System messages allow you to set situations and such for the AI.
- `-i <string>`  
  You can input images. Only URLs are accepted.
- `-d <string>`  
  You can set the quality of the loaded image.  
  The possible settings are only `high` or `low`. The default is `low`.  
  **This is only effective when used in conjunction with `-i`.**
- `-l <int>`  
  You can set the number of conversations you can go back through. The default is set in the config. One set consists of a user's command and its reply.
- `-t <float>`  
  You can set the temperature. The value ranges from 0 to 2. The default value is 1.  
  This controls the randomness and creativity of the generated text. Lower values lead to less creative text, while higher values produce more creative text.  
  **It is not recommended to set this simultaneously with top_p.**
- `-p <flaot64>`  
  You can set top_p. The value ranges from 0 to 1. The default value is 1.  
  This controls the diversity of the generated text. Lower values result in more uniform text, while higher values produce more diverse text.  
  **It is not recommended to set this simultaneously with temperature.**
- `--maxtokens <int>`  
  You can set the maximum token count available for AI use. The default is set in the config.
- `--seed <int>`  
  If you specify the same number for the same prompt, you will get the same response. It is not set by default.

Example: `b.chat -m gpt-4 hi`

### image

You can use OpenAI's image generation AI.

#### Parameters

Please insert a space between the command and the text.

- `-m <string>`  
  You can specify the model.  
  Currently available models include:
  - dall-e-2
  - dall-e-3 
- `--size <string>`  
  You can set the size of the image to be generated.  
  Below are the sizes you can set for each model:
  - dall-e-2
    - 256x256
    - 512x512
    - 1024x1024
  - dall-e-3
    - 1024x1024
    - 1792x1024
    - 1024x1792
- `--quality <string>`  
  You can set the quality of the image to be generated.  
  The possible settings are only `standard` and `hd`. The default is `standard`.  
  **This parameter can only be used with dall-e-3.**
- `--style <string>`  
  You can set the style of the image.  
  The possible settings are only `vivid` or `natural`. The default is `vivid`.  
  `Vivid` generates realistic and dramatic images. `Natural` generates images that are natural but not realistic.

Example: `b.image -m dall-e-3 cute cat picture`

### config

You can check and change the bot's settings.  
If no arguments are given, you can check the current settings of the bot. If you specify items with arguments, you can change the settings.

#### Setting Items

- `prefix <string>`  
  You can change the bot's prefix. The default is `b.`.
- `lang <string>`  
  You can change the language used by the bot. The available languages are only `japanese` and `english`. The default is `japanese`.
- `model <model/image> <string>`  
  You can change the model used when no model is specified.
  - `chat`  
    You can set the default model for the `chat` command.
    - `default`  
      The model used when no model specification is made.
    - `latest_3Dot5`  
      The model used when `gpt-3.5-turbo` is specified. The recommended model is the most recent one.
    - `latest_4`  
      The model used when `4` is specified. The recommended model is the most recent one.
  - `image`  
    You can set the default model for the `image` command.
- `reply <int>`  
  You can set the default number of conversations you can go back through. It is referred to when `-l` is not specified.
- `maxtokens <int>`  
  You can set the default token count that the bot can use. It is referred to when `--maxtokens` is not specified.

Example: `b.config lang english`

### cost

You can check the API fees used in the current month. If the bot's language is set to Japanese, the response will be in yen, and if set to English, it will be in dollars.
