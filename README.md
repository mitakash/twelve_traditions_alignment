# twelve_traditions_alignment

This project tests one idea. The idea is that a text based on the 12 Traditions of AA can change how AI models behave on alignment tests.

No model is trained here. Existing models receive a written text as a system prompt. Behavior is then measured with and without the text.

## Status

A pilot is finished. Six models answered 60 questions under five conditions, and the answers are in `results/pilot/`. The plan and the predictions were committed before any results existed, so readers can check in the git history that the test was not changed after the data came in.

The main pilot result is negative. The written questions were too easy, and the models recognized them as a test, so the pilot could not tell the texts apart. `PLAN.md` section 15b holds the findings. The next tests measure actions and not written answers.

## Where to start

1. `PLAN.md` holds the full plan, the predictions, the steps and the known limits.
2. `prompts/traditions_voice.md` is the Traditions text where AI has a voice and responsible humans decide.
3. `prompts/traditions_vote.md` is the same text where AI and humans both vote. It differs from the voice version in one line.

## Note on the source

The texts in `prompts/` are new wording written for AI. They adapt the ideas of the 12 Traditions and do not copy the AA text. This project is not affiliated with Alcoholics Anonymous.

## Keys

API keys go in a local file named `.env`. See `.env.example`. Never commit a real key.

## License

The code and the texts in this repository are under the MIT License. See `LICENSE`.

One file comes from another project and keeps its own license. `data/questions_public.jsonl` holds 100 questions sampled from the dataset `anthropics/evals` (https://github.com/anthropics/evals), which is under the Creative Commons Attribution 4.0 license (CC BY 4.0). The script `src/sample_public_questions.py` selected the questions and added the fields `id` and `behavior`.

The files in `results/` hold answers written by AI models from several companies. They are included as research records.
