# Automação de formulários com Selenium

Projeto em Python que lê dados de um CSV e preenche um fluxo web de várias etapas no Chrome ou no Edge. Os seletores são separados da configuração e cada tela tem sua própria classe no padrão Page Object.

## O que o script faz

- Lê as linhas de um CSV e usa suas colunas para preencher os formulários.
- Processa as linhas em sequência, na mesma aba. Dependendo do valor selecionado na terceira tela, pula duas etapas.
- Pode rodar sem janela ou com destaque visual das ações para acompanhar o fluxo.

O CSV incluído contém apenas dados fictícios. O projeto não inclui a aplicação web que recebe o formulário. Os seletores precisam corresponder à aplicação de teste escolhida; execute somente em ambiente autorizado, pois o fluxo pode enviar formulários.

## Como executar

Requisitos: Python 3.10+, Chrome ou Edge e um WebDriver compatível. O Selenium Manager pode baixar o driver quando há acesso à rede.

**macOS ou Linux**

```sh
git clone https://github.com/RamsesGoncalves/automation.git
cd automation
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cp .env.example .env
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/RamsesGoncalves/automation.git
cd automation
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

1. No `.env`, informe a `URL` do ambiente de teste. Se necessário, escolha `BROWSER=edge`.
2. Revise os XPaths em [`src/config.py`](src/config.py) e a correspondência das colunas em [`src/main.py`](src/main.py) antes de usar outro CSV. O arquivo de exemplo é [`src/plan/teste.csv`](src/plan/teste.csv).
3. A partir da raiz do repositório, execute `.venv/bin/python -m src.main` no macOS/Linux ou `.\.venv\Scripts\python.exe -m src.main` no Windows.

Para acompanhar as ações na tela, use `DISPLAY_MODE=true`. Ajuste `STEP_DELAY_MS` se quiser mais tempo entre as etapas. Mantenha o `.env` e arquivos locais com dados reais fora do Git.

## Estrutura

| Caminho | Conteúdo |
| --- | --- |
| [`src/main.py`](src/main.py) | Entrada do programa e sequência de ações |
| [`src/pages/`](src/pages/) | Page Objects das telas |
| [`src/config.py`](src/config.py) | Variáveis de ambiente e seletores |
| [`src/driver.py`](src/driver.py) | Configuração do Chrome e do Edge |
| [`src/csv_loader.py`](src/csv_loader.py) e [`src/plan/`](src/plan/) | Leitura do CSV e exemplo fictício |
