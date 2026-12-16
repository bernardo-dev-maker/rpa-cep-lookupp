#  RPA CEP Lookup

Robô RPA desenvolvido em UiPath para consulta automática de endereços a partir de um CEP, utilizando integração com a API pública ViaCEP.

##  O que o robô faz
- Pede ao usuário um CEP (8 dígitos).
- Valida se o CEP tem exatamente 8 dígitos.
- Chama a API do ViaCEP para buscar o endereço.
- Trata erros de conexão e CEP inexistente.
- Exibe o endereço formatado na tela.

##  Tecnologias e conceitos utilizados
- **UiPath Studio** (fluxo visual)
- **Input Dialog** (entrada de dados)
- **If** (lógica condicional)
- **HTTP Request** (integração com API REST)
- **Deserialize JSON** (tratamento de JSON)
- **Assign** (variáveis e montagem de texto)
- **Message Box** (saída de dados)
- **Try/Catch** (tratamento de exceções)
- **API ViaCEP** (https://viacep.com.br)

##  Fluxo As-Is → To-Be
- **As-Is:** O usuário digita o CEP em um site, copia o endereço manualmente.
- **To-Be:** O robô pergunta o CEP, consulta a API e mostra o endereço formatado automaticamente.

##  Como rodar
1. Abra o projeto no UiPath Studio.
2. Clique em **Run**.
3. Digite um CEP válido (ex: `01001000`).
4. Veja o endereço aparecer na tela.

## 📸 Evidência


---
Desenvolvido por [Bernardo Joaquim Domingos](https://github.com/bernardo-dev-maker)