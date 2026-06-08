# Pipeline CI/CD

SistForm utiliza **GitHub Actions** para integración continua y despliegue continuo.

---

## Workflows

### CI (`ci.yml`) — Integración Continua

Se ejecuta en cada `push` o `pull_request` a la rama `main`.

**Jobs:**
| Job | Runner | Pasos |
|-----|--------|-------|
| `build-and-test` | `ubuntu-latest` | Restore → Build backend → Build tests → Run tests |

**Propósito:** Verificar que el backend compila y las pruebas pasan antes de integrar cambios.

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x
      - run: dotnet restore AuthLogin/AuthLogin.csproj
      - run: dotnet restore AuthLogin.Tests/AuthLogin.Tests.csproj
      - run: dotnet build AuthLogin/AuthLogin.csproj --no-restore -c Release
      - run: dotnet build AuthLogin.Tests/AuthLogin.Tests.csproj --no-restore -c Release
      - run: dotnet test AuthLogin.Tests/AuthLogin.Tests.csproj -c Release --no-build
```

---

### Release (`release.yml`) — Despliegue Multiplataforma

Se ejecuta al pushear un tag `v*` (ej. `v4.2`) o manualmente desde `workflow_dispatch`.

**Jobs (orden secuencial):**

```
test → build-android
     → build-ios (macos-26)
     → build-maccatalyst (macos-26)
     → build-windows (windows-latest)
                ↓
            release (softprops/action-gh-release)
```

#### `test` — Pruebas unitarias
| | |
|---|---|
| **Runner** | `ubuntu-latest` |
| **Comando** | `dotnet test AuthLogin.Tests -c Release` |

#### `build-android` — APK Android
| | |
|---|---|
| **Runner** | `ubuntu-latest` |
| **Workload** | `maui-android` |
| **Java** | Microsoft JDK 17 |
| **TFM** | `net10.0-android` |
| **Artefacto** | `android-apk` (`*.apk`) |

#### `build-ios` — App iOS
| | |
|---|---|
| **Runner** | `macos-26` (Xcode 26.5) |
| **Workload** | `maui` (completo) |
| **Xcode** | `sudo xcode-select -s /Applications/Xcode_26.5.app` |
| **TFM** | `net10.0-ios` |
| **Artefacto** | `ios-app` (`*.app`) |
| **Nota** | `continue-on-error: true` (por compatibilidad de SDK) |

#### `build-maccatalyst` — App macOS
| | |
|---|---|
| **Runner** | `macos-26` (Xcode 26.5) |
| **Workload** | `maui` (completo) |
| **Xcode** | `sudo xcode-select -s /Applications/Xcode_26.5.app` |
| **TFM** | `net10.0-maccatalyst` |
| **Artefacto** | `maccatalyst-app` (`*.app`) |
| **Nota** | `continue-on-error: true` (por compatibilidad de SDK) |

#### `build-windows` — App Windows
| | |
|---|---|
| **Runner** | `windows-latest` |
| **Workload** | `maui` |
| **TFM** | `net10.0-windows10.0.19041.0` |
| **Artefacto** | `windows-app` (`*.exe`) |

#### `release` — Publicar Release
- Depende de todos los builds anteriores
- Descarga los 4 artefactos
- Crea un Release en GitHub con solo los ejecutables:
  - `*.apk` (Android)
  - `*.app` (iOS)
  - `*.app` (macCatalyst)
  - `*.exe` (Windows)

---

## Consideraciones Importantes

### .NET 10 y Xcode 26.5
- El SDK de iOS para .NET 10 requiere **Xcode 26.5**.
- El runner `macos-latest` tiene Xcode 16.4 (incompatible).
- Se usa `macos-26` con `sudo xcode-select -s /Applications/Xcode_26.5.app`.

### Permisos
El workflow de Release requiere:
```yaml
permissions:
  contents: write
```
Esto permite que `softprops/action-gh-release` cree el release y suba los artefactos.

### Ejecutables Solamente
El release filtra solo archivos ejecutables:
```yaml
files: |
  android-apk/**/*.apk
  ios-app/**/*.app
  maccatalyst-app/**/*.app
  windows-app/**/*.exe
```

---

## Cómo Disparar un Release

```bash
# Crear tag y pushear (ejemplo con v4.2)
git tag v4.2
git push origin v4.2

# O forzar actualización de tag existente
git tag -f v4.2 main
git push --force origin v4.2
```

El workflow se ejecutará automáticamente y, al completarse, creará un Release en GitHub con los ejecutables de las 4 plataformas.
