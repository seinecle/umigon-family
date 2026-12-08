# Umigon decision

This module resolves sentiment signals already attached to a document or sentence. `SentimentDecisionMaker` checks negation, moderators, sarcasm and punctuation. `FinalDecisionMaker.takeIt()` returns the resulting `Document`. The [core classifier](../umigon-core/) owns the order in which these decisions run.

Use `mvn -pl :umigon-explain -am clean test` from the repository root to exercise decision changes through the [classification and explanation test](../umigon-explain/src/test/java/net/clementlevallois/umigon/explain/tests/GeneralTest.java).
