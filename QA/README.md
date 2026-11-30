# 🤖 QA Automation - Robot Framework and Cypress 

Repositório criado para voltar para a carreira de QA, focando retomar os conhecimentos, me modernizar e conseguir melhores oportunidades profissionais

<br>

# ⚒️ Tecnologias utilizadas

- Python 3.14+
- Robot Framework

<br>


# 🚀 Como configurar e rodar localmente

1. Clonar o repositório

```bash
git clone https://github.com/danieldilorenzo/repo
cd repo  
```

2. Criar e ativar o ambiente virtual

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Instalar as dependências e inicializar os navegadores

```bash
pip install -r requirements.txt
rfbrowser init
```

4. Executar os testes

Para rodar toda a suíte salvando os relatórios na pasta results/:

```bash
robot -d results tests/
```

Para rodar apenas os testes de interface (UI):
```bash
robot -d results tests/ui/
```

<br>

# 📊 Relatórios de Execução

Após cada execução, o Robot Framework gera automaticamente os seguintes arquivos dentro da pasta results/ (ignorada no versionamento):

log.html: detalhamento passo a passo da execução e evidências de erro.

report.html: resumo executivo com métricas de aprovação e falha.

<br>

# 🌐 Sites para teste

[Sauce Demo](https://saucedemo.com)

[Automation Exercise](https://automationexercise.com)

[The Internet](https://the-internet.herokuapp.com)

[Practice Software Testing](https://practicesoftwaretesting.com)

[BugBank](https://bugbank.netlify.app)

[ServeRest](https://front.serverest.dev)

[Restful Booker](https://restful-booker.herokuapp.com)
