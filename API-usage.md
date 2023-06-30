## API

The official API endpoint is at [https://push.meowbot.page/push](https://push.meowbot.page/push). You can use GET or POST method to interact with the API.

**For developers: It is recommended to include your application info (name, version, etc...) in your request's User Agent. We will collect it (in the future) to improve our API.**

### Push API v1

This is the simpler way to use the push api.

#### GET method

| Name | Required | Type | Description |
| ---- | -------- | ---- | ----------- |
| token |   True   | String | The token you get from the bot |
| text |   True   | String | Text message you wish to push |
|thread_id| False | Number | Thread ID when in a group that enabled `topic` mode. |
| html |   False  | Boolean | Enable [Telegram HTML formatting](https://core.telegram.org/bots/api#html-style) |

The response will be `ok` if your message is pushed without problem.
The response will be `Bad request` if some required params are missing.
Otherwise the response will be the error message.

**For example:**

Make a get request to `https://push.meowbot.page/push?token=12345&text=Hello` will result in message `Hello` being pushed to user with token `12345` (if the token exists)

#### PUSH method

Params in PUSH method are in JSON form.
All PUSH requests must set `Content-Type` to `application/json` in their headers.

| Name | Required | Type | Description |
| ---- | -------- | ---- | ----------- |
| token |   True   | Number | The token you get from the bot |
| text |   True | String | Text message you wish to push, or caption of the file. |
|thread_id| False | Number | Thread ID when in a group that enabled `topic` mode. |
| html |   False  | Boolean | Enable [Telegram HTML formatting](https://core.telegram.org/bots/api#html-style). |
| buttons | False | InlineKeyboardButton[][] | See [Telegram docs](https://core.telegram.org/bots/api#inlinekeyboardmarkup). |
| version | False | Number | This field must be `1` when using push API v1. |

*Currently `callback_data` buttons don't have any effect.*

**For example:**

```JSON
{
    "token": 12345,
    "text": "<b>Hello</b> <i>world</i>",
    "html": true,
    "buttons": [[{
        "text": "Open URL",
        "url": "https://meowbot.page/"
    }]]
}
```

Message **Hello** *world* will be pushed to token `12345`, with one button `Open URL` below it. 

![Alt text](image.png)

### Push API v2

The push API v2 provides rich content types support. 
It allows you to directly use some of telegram's API methods. You can read telegram's documents [here](https://core.telegram.org/bots/api#available-methods).
Currently only methods starting with `send` are allowed.

Push API v2 only support `POST` method.
All PUSH requests must set `Content-Type` to `application/json` in their headers.

| Name | Required | Type | Description |
| ---- | -------- | ---- | ----------- |
| token |   True   | String | The token you get from the bot |
| version | True  | Number | This field must be `2`. |
| method  | True  | String | The telegram method you wish to use. Must start with `send`. |
| params  | True  | Object | The request params. |

*`chat_id` field in `params` will be replaced by real chat_id got from token. You can safely remove `chat_id` in `params`.*
