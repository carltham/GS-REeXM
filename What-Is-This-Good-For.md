# What is this good for?

REeXM is the member of the REeX family for LLM models.

GSModel, a language model written in the REeX family, needs REeXM to:
- load a model file: its configuration, vocabulary and weights, in full or in fewer bits per weight;
- turn text into tokens and back;
- run tokens through the model's layers: norm, attention, feed-forward, with a cache of earlier positions;
- choose the next token from the scores, with a temperature and a seed;
- keep a conversation as a session, and continue it;
- notice tool calls in what the model writes, hold them back from the client, and feed the tools' results back to the model;
- train a model: measure the loss, find each weight's effect on it, move the weights, and save them.
