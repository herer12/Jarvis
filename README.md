# Jarvis

## Ziel
Das Ziel ist es, dass jarvis meine Sprachbefehle versteht und diese ausführt und alles lokal läuft.

## Technologien
- Backend = Java
- Speech to Text = Whisper (small model)
- Text to Speech = Piper 
- LLM Groß = 
- Memory = SQLite
- Wake Word = Jarvis

## Umsetzung 08.08.2026
ich baue ein wake word ein, dass aktiviert text to speech, dieses wir an ein kleines model geschickt welche erkennt, was der user will. Wenn das für dieses kleine model möglich ist, auszuführen wird es gemacht und dann eine antwort gegeben.
Wenn es das kleine Modell nicht schafft, dann wird ein größeres Modell verwendet.