# Bad Score API
With the world's best conversational sentence classification technology, you can accurately and flexibly identify abusive or sensational sentences in in-game chat, real-time broadcast chat, bulletin board comments, and multilingual communication. Using this API, you can also get a variety of options in the traditional word and phrase filter method (WPF), and cover most languages with statistical-based probabilistic similarity-based classification techniques (STAPX). Our deep neural network model-based sentence classification technique (DPD) scored more than 99.3% of F1 score (in Korean), and you can utilize even the highest reliability classification technique (HB10A) verified by 10 panels in a short time by crowdsourcing.
# Scoring and Scope
- The more a given sentence violates the SimSimi content rules, the higher the score.
SimSimi content rules

- The Bad Score API determines the expressions in which the sentence itself directly violates the content regulation for dialogue sentences mainly used for chatting. However, it is excluded from the scope of discrimination in the context of the previous dialogue or the meaning and multi-semantic expression formed in response to the utterance of the counterpart.
# Request
You can receive a response by requesting to the Bad-Score API endpoint(`https://wsapi.simsimi.com/{VERSION}/classify/bad`) with the appropriate method(POST), project key, and required parameters(`sentence`, `lang`, `type`).
# BadScore Supported Languages
Most language codes are the same as ISO-639-1, but note that there are other cases(*).
> Only 9 language chatbot BadScore.

# BadScore Status Code
This warning 4 status code is good.