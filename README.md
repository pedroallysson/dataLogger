# 🌡️ Monitoramento de Temperatura e Umidade com Labrador

Sistema de monitoramento desenvolvido com a placa Labrador, o sistema consiste em coletar dados de temperatura e umidade e salvar as leituras no cartao SD.


## ⚙️ Hardware Utilizado

- 🐶 [Placa Labrador](https://caninosloucos.org/)
- 🌡️ Sensor AHT10 (temperatura e umidade)
- 💾 Cartão MicroSD



## 📋 Funcionalidades

- Leitura periódica de temperatura e umidade
- Armazenamento dos dados no cartão SD

## 🔧 Configuração do Ambiente
- **Passo 1:** Atualizando o Gerenciador de Pacotes (APT)
     ```
     sudo apt update 
 Quando solicitado, digite a senha padrão: **caninos**
 - **Passo 2:** Instalando as dependências do Python e Pip:
   ```
       sudo apt install python3-dev python3-pip python3-setuptools libffi-dev libssl-dev curl
- **Passo 3 :** Crie o ambiente com:
    ```
        python3 -m venv .venv

- **Passo 4:** Em seguida, ative o seu ambiente virtual usando o comando:
    ```    
        source .venv/bin/activate

- **Passo 5:** Feito isso, você pode instalar a biblioteca **python-periphery**, que fornece acesso direto e eficiente a periféricos de hardware em sistemas Linux (como GPIO, I²C, SPI e UART):

  ```bash
  pip install python-periphery

📘 [Dúvidas? Consulte a documentação](https://labiras.notion.site/Configura-es-de-Ambiente-Python-27667aa65953814f84c5c14dcfa582ca)


## 🚀 Como usar

1. **Clone este repositório:**
    ```bash
    git clone https://github.com/pedroallysson/dataLogger.git
    cd dataLogger
    ```

2. **Conecte os pinos do AHT10 corretamente à placa Labrador:**
   
      🛠️ [Consulta rápida da pinagem GPIO da Labrador](https://labiras.notion.site/Pinagem-e-Esquema-GPIO-do-Labrador-27667aa65953815184e6e6926790b9e7)

   
3. **Ajustes no código:**
    - Verifique se o caminho do I²C (`I2C_BUS`) corresponde ao seu sistema.
    - Atualize o caminho do cartão SD:  
      ```python
      SD_CARD = "/caminho"  # o seu ponto de montagem real
      ```

4. **Execute o script:**
    ```bash
    python3 data_logger.py
    ```


## 💾 Formato dos Dados Salvos

Um arquivo chamado `dados_sensor.txt` será criado no cartão SD e o dados serão armazenados com o seguinte formato:

```csv
data,temperatura,umidade
2025-10-02 14:23:10,26.35,58.27
2025-10-02 14:23:20,26.37,58.18
```


## 📁 Estrutura do Projeto
    dataLogger/
    ├── data_logger.py       # Código principal de leitura e salvamento
    ├── README.md            # Documentação do projeto

