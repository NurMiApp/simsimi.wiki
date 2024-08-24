# Teach API
When using the SmallTalk API, you can give priority to talksets taught by Teach API.
If you want to use the features of the Teach API, you need the standard version of the SmallTalk API.
# Teach
You can teach a talkset by requesting to the Teach API endpoint(`https://wsapi.simsimi.com/{VERSION}/teach`) with the appropriate method(POST), project key, and required parameters(`qtext`, `atext`, `lang`, `teach_key`). The talkset will be saved on corresponding project. The teach_key value can be used for classifying talksets.
# SmallTalk API
You can utilize taught talksets by SmallTalk API with project's API key and teach_key. The talksets taught by Teach API can be answered first in SmallTalk API. See the (Response Control) for instructions on how to use it
# Talksets Manager
You can access the administration page through the project dashboard. The current administration page allows you to view and delete the talksets you taught.
# Teach Status Code
Can 3 status code is good.