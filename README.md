# Oops! An error message study

**Do helpful error messages help people fix form mistakes faster than vague ones?**

Oops! is a small usability study kit. It's a website with a pretend signup form in two versions:

| | Example message for a date typed as `5/3/1998` |
| --- | --- |
| **Version A: vague** | Invalid date |
| **Version B: helpful** | Write the date as DD/MM/YYYY, for example 05/03/1998. |

Both versions have the same fields, layout, colours and behaviour. **Only the words of the error messages change**, so any difference in how people perform comes from the words.

## How the study works

- **Design:** within-subjects. Every participant uses both versions.
- **Counterbalancing:** odd-numbered participants (P01, P03…) see A first, even-numbered (P02, P04…) see B first, so practice doesn't favour one version.
- **Seeded mistakes:** each task gives the participant a card of details to type exactly, with mistakes built in: an incomplete email, a phone number in the wrong format and a date in the wrong format. They also make up a password that has hidden rules. Task 1 and task 2 use different cards with the same kinds of mistakes.
- **Think-aloud:** participants say what they're thinking while the researcher takes notes.

### What is measured

| Measure | How |
| --- | --- |
| Time to finish | Seconds from the form appearing to a successful submit |
| Failed tries | Submits that still had mistakes |
| Finished | Whether they completed it or pressed "I'm stuck" (appears after 3 failed tries) |
| Ease | Single Ease Question, 1 (very difficult) to 7 (very easy) |
| Clarity | How clear the messages were, 1 to 7 |
| Preference | Which form made mistakes easier to fix |
| Comments and notes | Participant's comment and the researcher's observations |

The Results page shows averages for A and B, a headline finding, a preference tally and a table of every session. Results can be copied or downloaded as CSV for Google Sheets or Excel.

## Privacy

- Participants see a consent screen first.
- Only participant numbers are stored, never names.
- Nothing typed into the form is stored, only counts and times.
- All data stays in the browser of the device running the study (`localStorage`). Nothing is sent anywhere.

## Run it

It's one file with no installation or build step.

- **Locally:** open `index.html` in a browser.
- **Online:** upload `index.html` to GitHub Pages or Netlify.

Run every session on the same device and browser, because results are saved there. Export the CSV regularly as a backup.

## Files

- `index.html`: the whole website (HTML, CSS and JavaScript, with comments in plain language)
- `README.md`: this file

## Built with

Plain HTML, CSS and JavaScript, with no frameworks. Font: Archivo from Google Fonts.

## Limitations

This is a small study, typically 8 to 12 participants. Participants type details they are given rather than their own, the study is in English, and it is designed for desktop use. Treat the results as early evidence, not proof.

## Ideas for a next version

- Version C: show format hints before anyone types
- Test with older adults or first-time smartphone users
- Messages in Hindi or Marathi
- A mobile version of the study
