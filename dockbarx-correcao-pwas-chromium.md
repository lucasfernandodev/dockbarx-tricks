# DockbarX não reconhecia corretamente os webapps do Chromium

## Problema

Os aplicativos web (PWAs) criados pelo Chromium não estavam sendo identificados corretamente pelo DockbarX.

O DockbarX já possuía funções para reconhecer navegadores baseados no Chromium, obter o ID do PWA a partir do `WM_CLASS` da janela e localizar o lançador `.desktop` correspondente ao argumento `--app-id=`.

Entretanto, o nome do executável `chromium` não estava incluído na lista de navegadores reconhecidos. Por isso, a rotina específica de identificação dos PWAs não era acionada para o Chromium instalado no sistema.

## Exemplo: Claude

O arquivo `.desktop` original do Claude, localizado em:

```text
~/.local/share/applications/chrome-fmpnliohjhemenmnlpbfagaolkdacoja-Default.desktop
```

é:

```ini
[Desktop Entry]
Version=1.0
Terminal=false
Type=Application
Name=Claude
Exec=/usr/bin/chromium --profile-directory=Default --app-id=fmpnliohjhemenmnlpbfagaolkdacoja
Icon=/home/ant/.local/share/icons/hicolor/256x256/apps/chrome-fmpnliohjhemenmnlpbfagaolkdacoja-Default.png
StartupWMClass=crx_fmpnliohjhemenmnlpbfagaolkdacoja
```

**Não foi necessário modificar esse arquivo `.desktop`.** Ele já estava configurado corretamente. O problema estava na lista de navegadores reconhecidos pelo DockbarX.

## Resolução

Arquivo:

```text
/usr/lib/python3/dist-packages/dockbarx/dockbar.py
```

Localize o método `__is_chromium_based()` e adicione `"chromium"` à tupla `apps`.

### Antes

```python
def __is_chromium_based(self, text):
    apps = ("chromium-browser", "chromium-devel",
            "google-chrome", # "google-chrome-beta", "google-chrome-unstable",
            "microsoft-edge", # "microsoft-edge-beta", "microsoft-edge-dev",
            "brave-browser",
            "vivaldi-stable", "vivaldi-snapshot")
    for app in apps:
        if app in text:
            return True
    return False
```

### Depois

```python
def __is_chromium_based(self, text):
    apps = ("chromium-browser", "chromium-devel",
            "google-chrome", # "google-chrome-beta", "google-chrome-unstable",
            "microsoft-edge", # "microsoft-edge-beta", "microsoft-edge-dev",
            "brave-browser", "chromium",
            "vivaldi-stable", "vivaldi-snapshot")
    for app in apps:
        if app in text:
            return True
    return False
```

A única alteração necessária foi adicionar:

```python
"chromium"
```

à lista de navegadores reconhecidos pelo método `__is_chromium_based()`.

## Como a identificação funciona

Com essa alteração, o DockbarX passa a reconhecer `chromium` como um navegador baseado no Chromium e pode utilizar o fluxo de identificação de PWAs que já existia no código:

1. Reconhece `chromium` como um navegador baseado no Chromium.
2. Consulta o `WM_CLASS` da janela.
3. Identifica o prefixo `crx_` e extrai o ID do PWA.
4. Procura o lançador `.desktop` cujo comando contém o mesmo argumento `--app-id=`.
5. Associa a janela ao lançador correspondente, utilizando sua identificação e seu ícone.

No exemplo do Claude, o ID extraído de:

```text
crx_fmpnliohjhemenmnlpbfagaolkdacoja
```

é:

```text
fmpnliohjhemenmnlpbfagaolkdacoja
```

Esse valor corresponde ao ID informado no argumento `--app-id=` do arquivo `.desktop`.

## Resultado

Depois de adicionar `"chromium"` à lista em `dockbar.py`, o DockbarX passou a identificar corretamente o webapp Claude e associá-lo ao seu lançador original.

**Não foi necessário alterar o arquivo `.desktop`, o `Exec`, o `Icon` ou o `StartupWMClass` do Claude.** A correção foi feita somente no reconhecimento do navegador pelo DockbarX.

**Observação:** essa alteração resolve a identificação dos PWAs do Chromium. Ela não modifica diretamente a lógica de edição manual de identificadores nem comprova a correção do problema separado em que o ícone desaparecia após essa edição.
