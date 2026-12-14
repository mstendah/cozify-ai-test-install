# Cozify (dev, AI test)

Test build of the combined Cozify Home Assistant integration with optional AI help for appliance learning,
domain `cozify_ai`. It runs beside the other Cozify integrations and takes nothing over from them.

AI help is off by default. It needs an AI Task of the user's own (Home Assistant) and the option
"Let your AI service suggest names for unknown events" under *Devices that help*. Learning decides; the AI only
reads sentences, offers names and explains, and every change is confirmed with one tap.

This branch holds only the installable folder, written by tools/make_dev.py from the source branch.
