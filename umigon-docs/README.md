# How Umigon classifies text

1. The [tokenizer](https://github.com/seinecle/umigon-tokenizer) turns text into `TextFragment` objects. Words, punctuation, whitespace, emoji and emoticons have distinct types. Those types come from the separate `umigon-model` dependency.
2. [N-gram operations](https://github.com/seinecle/umigon-ngram-ops) group fragments into sentences and generate expressions such as “United States” from their terms.
3. [Core](../umigon-core/) matches terms and expressions to a language’s lexicons. The [lexicon library](https://github.com/seinecle/umigon-lexicons) evaluates conditions using the surrounding text. Edit the word lists and expressions in the [resource tree](https://github.com/seinecle/umigon-static-files).
4. [Decision](../umigon-decision/) resolves conflicting signals, including negation and moderation. The classified `Document`, decisions and heuristic results use the [classification model](https://github.com/seinecle/umigon-model-classification).
5. [Explain](../umigon-explain/) renders the result for a reader. The language of the explanation can differ from the language of the input. The [integration test](../umigon-explain/src/test/java/net/clementlevallois/umigon/explain/tests/GeneralTest.java) classifies English text and checks the French sentiment label.

Configure the resources before running the classifier and run `mvn clean test` from the parent project. [Resource setup](https://github.com/seinecle/umigon-static-files)
