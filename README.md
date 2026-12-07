# Which UofT library will you meet the love of your life?

**TUT0201 Group 18** · Yaohan Soon · Shuchang Fan · Georgia Blaugh

## Domain
Entertainment. A short personality quiz matches you to a UofT library where you'll "meet the love of your life". You can save your result, see your past results, find people who answered like you, and see your library on a campus map.

## User stories
| # | User story | Lead |
|---|---|---|
| 1 | As a student, I want to answer a short quiz so I can find out which UofT library I'll meet my match at. | Shuchang |
| 2 | As a quiz maker, I want to edit the questions and answers, and undo mistakes, so the quiz stays fun and accurate. | Shuchang |
| 3 | As a student, I want to save my result under my name so I can come back to it later. | Yaohan |
| 4 | As a returning student, I want to see all my past results, newest first, so I can see how my answers changed. | Yaohan |
| 5 | As a student, I want to find other people matched to my library with similar answers so I can meet them. | Georgia |
| 6 | As a student, I want to see where my library is on campus so I can find it. | Georgia |

## Use cases (MVP)
| Use case | Lead | Main flow | Alternative flows |
|---|---|---|---|
| Take quiz | Shuchang | Enter a name, answer 9 questions, see the matched library and a description | Go back to change an answer |
| Edit quiz | Shuchang | Edit a question, its options or their points, then save | Undo the last change; invalid edits show an error |
| Save result | Yaohan | Save name, date, answers and library | Blank name or unknown library shows an error |
| View history | Yaohan | List all results saved under the name, newest first | Blank name or no results shows a message |
| Find matches | Georgia | List people with the same library, ranked by answer similarity | No matches, or the database can't be reached, shows a message |
| Library map | Georgia | Show the matched library's position on a campus map | Unknown library shows an error |

## Entities
- **Quiz**: `title`, `questions`; `score(chosenIndices)`, `bestLibrary(scores)`
- **Question**: `text`, `options`
- **AnswerOption**: `text`, `weights` (points per library)
- **Library** (enum): `displayName`, `descriptions`
- **QuizResult**: `userName`, `dateTaken`, `chosenIndices`, `matchedLibrary`; `similarityTo(other)`
- **Match**: `quizResult`, `similarityPercentage`
- **LibraryLocation**: `library`, `address`, `latitude`, `longitude`

## API usage
**Firebase Admin SDK + Cloud Firestore** ([docs](https://firebase.google.com/docs/firestore)). Successfully called.
- Save result adds one document to the `quizResults` collection.
- View history queries documents by `userName`.
- Find matches queries documents by `matchedLibrary`.

Only `FirestoreQuizResultDAO` talks to Firestore; interactors depend on small data access interfaces.

## Design
- **Clean Architecture**: entities, use cases, interface adapters, and frameworks/drivers (Swing views, Firestore DAO), with `app/Main.java` wiring them together.
- **SOLID**: Single Responsibility, Interface Segregation and Dependency Inversion.
- **Design pattern**: Memento, used for undo in Edit quiz (`QuizDraft` is the originator, `EditHistory` the caretaker).

## How to run
1. Java 17 and Maven.
2. Put the Firebase service account key at the project root as `serviceAccountKey.json` (ask the team; it is git-ignored and must never be committed).
3. Run `app.Main`, or `mvn compile exec:java -Dexec.mainClass=app.Main`.
4. Run the tests with `mvn test`.
