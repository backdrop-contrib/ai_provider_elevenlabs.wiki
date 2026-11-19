## AI Provider ElevenLabs

Turn written text into spoken audio or transcribe recordings in Backdrop with ElevenLabs. Set a default voice or choose a voice for an individual request.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Create an ElevenLabs API key and store it as an Authentication key in Backdrop. Manage Backdrop keys at `admin/config/system/keys`.
3. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). Select **ElevenLabs API Key**. Optionally set **Default ElevenLabs Voice ID** for requests that omit an ElevenLabs-specific voice ID. Save the settings.
4. Choose a provider and model for the relevant operation in **Default Models** (`admin/config/ai/settings/defaults`), or select the model in the module that uses it.

## Use and troubleshoot

In a feature that supports text-to-speech, select an ElevenLabs model and test a short sentence. Use the custom voice ID field in the shared text-to-speech form to override the default. Pick a voice available to your account and compatible with the chosen model. [ElevenLabs Voice Library](https://elevenlabs.io/app/voice-library)

To transcribe audio, choose **Scribe v2** or **Scribe v1** in a speech-to-text feature and submit a short recording. The adapter discovers text-to-speech models through the ElevenLabs API and supplies the Scribe model list for transcription. The model catalog can classify voice-conversion models, while the adapter exposes audio generation and transcription as its request operations.

If text-to-speech models or voices are missing, check the key and its access to the ElevenLabs models and voices endpoints. If synthesis reports a plan restriction, choose a premade voice supported by your account, such as Rachel (`21m00Tcm4TlvDq8ikWAM`).
