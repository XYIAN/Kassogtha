# Kassogtha

> **Status: frozen, not maintained.** A student project from spring 2021, preserved as-is. Not actively developed.

Kassogtha is a JavaFX desktop application for editing video *localizations* (bounding-box annotations on video frames) that were created in [Cthulhu](https://github.com/mbari-media-management/cthulhu), a video annotation tool from MBARI (Monterey Bay Aquarium Research Institute). It talks to a running video player over ZeroMQ using the Sharktopoda client from MBARI's [vcr4j](https://github.com/mbari-media-management/vcr4j) library, lists the localizations in a table, and lets you rename the concept on a localization, seek the video to it, delete it, and save the result as JSON.

![Kassogtha logo](project/src/main/resources/kassogthaLogo.jpg)

## What it does

- Receives localizations from the video player via vcr4j's Sharktopoda client (ZeroMQ), shown in a table
- Seek the video to a selected localization (`seek` / play buttons)
- Edit the concept (name) of a localization with an autocomplete combo box filled from a concept list (`project/src/main/resources/concepts.json`)
- Upload a JSON file to replace the autocomplete concept list (see `sample_concept.json` for the shape)
- Delete localizations; save the edited set to a JSON file

The UI was first sketched in draw.io; the mockups are in [`mockUps/`](mockUps/): [UI_Mockup.drawio](mockUps/UI_Mockup.drawio) and [KassogthaMockupRubino.drawio](mockUps/KassogthaMockupRubino.drawio). Open them at [app.diagrams.net](https://app.diagrams.net/).

## Team

Credited by GitHub or commit-author name as shown in the git history (2021-03-10 to 2021-05-12):

| Contributor | Visible in the history as |
|---|---|
| Kyle Dilbeck ([XYIAN](https://github.com/XYIAN)) | Initial repo, UI mockup, Maven project layout, name column and clear button, concept loading and dependency/module updates (okhttp, JSON to concept list), README |
| Federico Rubino ([FedericoRubino](https://github.com/FedericoRubino)) | Table view and its listeners, seek button wiring, concept combo box and autocomplete, play button, delete, upload-concepts button, second UI mockup |
| Frank Piva ([frankpiva](https://github.com/frankpiva)) | Save button and Gson JSON output, save dialog, seek/focus on a single localization using RxJava |
| Brian Schlining | Commits making seek work, the text field editing a concept, and an autocomplete demo (`FilteredComboBoxDecoratorDemo`) |
| jerrykankelborg | Save dialog on the save button and backend code for the upload button |

"Visible in the history" is a summary of commit messages, not a complete account of who did what.

## Stack (as it was)

Java 11, JavaFX 15.0.1, RxJava 2.2.18, Gson 2.8.6, vcr4j 4.4.1 (jre11 build, Sharktopoda client), SLF4J/Logback, Maven with the `javafx-maven-plugin`.

## Building and running

This probably no longer works without effort. If you want to try:

1. Use JDK 11.
2. The vcr4j artifacts are resolved from the GitHub Packages Maven repository `https://maven.pkg.github.com/mbari-org/maven` (see `project/pom.xml`). GitHub Packages generally requires authentication, so you may need credentials configured in your Maven `settings.xml`.
3. Then:

```
cd project
mvn clean javafx:run
```

It also expects a compatible MBARI video player (Sharktopoda) to be running and sending localizations over ZeroMQ.

## Notes

- Code is preserved as it was left in May 2021. No dependency updates or fixes are planned.
- Earlier versions of this README had links to a retired GitHub Projects board and an MBARI issue tracker page that no longer resolve; they were removed.
