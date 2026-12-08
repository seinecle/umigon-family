# Umigon explain

Pass a classified `Document` and an output language tag to `UmigonExplain.getSentimentPlainText` for a localized label. Use `getExplanationsOfDecisionsPlainText` for the decisions and `getExplanationOfHeuristicResultsPlainText` for the underlying rule matches. The [controller](src/main/java/net/clementlevallois/umigon/explain/controller/UmigonExplain.java) also exposes HTML and JSON variants.

Translations come from the [Umigon resource tree](https://github.com/seinecle/umigon-static-files). Run `mvn -pl :umigon-explain -am clean test` from the repository root for the [classification and explanation test](src/test/java/net/clementlevallois/umigon/explain/tests/GeneralTest.java).
