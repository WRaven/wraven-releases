# wraven-releases

Publiczne wydania aplikacji WRaven. To repozytorium zawiera **wyłącznie** gotowe paczki i podpisane manifesty aktualizacji — kod źródłowy pozostaje w prywatnym repozytorium.

## Drozd Agent Manager (DAM)

Samodzielna aplikacja Windows (x64): czat z Gemini, GitHub Copilot i lokalnymi modelami (Ollama), przeglądarka modeli Hugging Face, terminal PowerShell z zatwierdzaniem poleceń agenta.

Każde wydanie DAM zawiera:

| Plik | Opis |
|---|---|
| `DrozdAgentManager-<wersja>-win-x64.zip` | paczka programu (rozpakuj i uruchom `DrozdAgentManager.exe`) |
| `dam-manifest.json` | wersja, nazwa paczki, rozmiar i suma SHA-256 |
| `dam-manifest.sig` | podpis ECDSA P-256 manifestu |

Program sam sprawdza wydania w tym repozytorium (zakładka **Aktualizacje**). Aktualizacja jest instalowana tylko wtedy, gdy podpis manifestu zgadza się z kluczem wbudowanym w program, a suma SHA-256 paczki — z manifestem.

Ręczna weryfikacja paczki (PowerShell):

```powershell
Get-FileHash .\DrozdAgentManager-<wersja>-win-x64.zip -Algorithm SHA256
# porównaj z polem "sha256" w dam-manifest.json
```