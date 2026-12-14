# Fechadura digital por senha

Projeto de **Jordano Paganini**, desenvolvido no simulador **Digital**, de Helmut Neemann, para a disciplina de Sistemas Digitais Experimental do IFC – Campus Luzerna.

O circuito autentica senhas numéricas de quatro dígitos, comporta até **32 registros de usuários** e contabiliza os acessos de cada um. Foi desenvolvido por esquemas lógicos, integrando circuitos combinacionais e sequenciais. A implementação e a validação do projeto são em simulação.

![Visão geral do circuito no Digital](images/fechadura-simulacao.png)

## Arquivos

- `Fechadura.dig`: circuito principal, com os dados de memória salvos pelo autor.
- `CD4511.dig`: subcircuito de decodificação BCD para sete segmentos necessário para abrir a simulação; mantenha-o na mesma pasta do circuito principal.
- `images/fechadura-simulacao.png`: captura geral do circuito no simulador.
- `LICENSE`: licença MIT do projeto, respeitados os direitos sobre componentes de terceiros.

## Como abrir

1. Obtenha o [simulador Digital](https://github.com/hneemann/Digital), seguindo os requisitos de Java indicados pelo próprio projeto.
2. Baixe este repositório completo pelo botão **Code → Download ZIP** e extraia a pasta, ou use `git clone https://github.com/JordanoPaganini/fechadura-digital.git`.
3. No Digital, abra `Fechadura.dig`. Deixe `CD4511.dig` ao lado dele.
4. Inicie a simulação pelo botão triangular da barra de ferramentas. O circuito contém um clock configurado para 1 kHz.

## Como usar

### Digitar uma senha

Acione e solte, individualmente, os botões correspondentes aos quatro algarismos. As entradas `T_0` a `T_9` representam os números de 0 a 9. Cada tecla deve ser solta antes do próximo acionamento, inclusive quando houver dígitos repetidos. Os displays apresentam os algarismos digitados.

Após o quarto dígito, a verificação começa automaticamente. O circuito percorre a memória até encontrar uma senha ocupada correspondente ou esgotar os 32 endereços. A saída **FECHADURA ABERTA** representa a liberação do acesso. Uma autenticação válida incrementa a contagem do endereço correspondente. A temporização de liberação utiliza 5000 ciclos do clock de 1 kHz, equivalentes nominalmente a 5 segundos.

**Demonstração com o arquivo fornecido:** a memória de senhas contém a senha **1234** no endereço **31**, correspondente a `User31`. Os demais registros estão vazios. A memória de contagens foi preservada como salva: endereço 01 com 1001 e endereço 31 com 36; demais endereços com zero. Esses valores são o conteúdo inicial do arquivo, não uma medição realizada para esta documentação. Ao testar acessos, os valores da sessão podem mudar.

### Consultar os acessos

Os quatro botões de menu estão à direita do teclado numérico, no topo do esquema. Seus sinais são:

| Entrada | Ação |
| --- | --- |
| `T_Cnt` | Entrar na consulta de usuários. |
| `T_Prox` | Avançar o usuário selecionado, de `User00` a `User31`. |
| `T_Select` | Exibir a quantidade de acessos do usuário selecionado. |
| `T_Exit` | Voltar da contagem para a seleção; pressionar novamente para sair ao modo normal. |

Acione e solte os botões em cada operação. Faça a consulta com o sistema em repouso, após a conclusão da autenticação. A contagem é exibida em até quatro dígitos decimais.

### Preparar outras senhas

Não há menu de cadastro pelo teclado. Para preparar outros dados, pare a simulação e edite o conteúdo da EEPROM de **MEMORY - PASSWORD** nas propriedades do componente no Digital. Cada endereço, de 0 a 31, representa um usuário. O registro tem 15 bits: o bit 14 indica ocupação e os 14 bits inferiores armazenam o valor numérico da senha.

Para um registro ocupado, use `16384 + senha` em decimal, ou `0x4000 | senha` em notação binária/hexadecimal. Por exemplo, a senha decimal 1234 resulta em `0x44D2`. Posições vazias usam zero; uma senha válida `0000` exige o bit de ocupação, resultando em `0x4000`. Digite sempre quatro algarismos, incluindo zeros à esquerda. Evite repetir a mesma senha em usuários diferentes, pois a busca é sequencial.

A EEPROM de **MEMORY - COUNTER** guarda a contagem no mesmo endereço do usuário. Para uma nova demonstração com contagens zeradas, edite essa memória separadamente. Salve uma cópia caso queira preservar o arquivo original.

## Organização do circuito

- **Password Input / Password Display:** codificação das teclas, detecção de acionamento, acumulação numérica em 14 bits e armazenamento dos dígitos exibidos.
- **Memory / Password Verification:** EEPROM de 32 palavras de 15 bits, endereçamento sequencial e comparação com indicação de ocupação.
- **System Reset:** temporização e reinicialização dos estados do sistema.
- **Counter Menu / Counter Adder:** seleção de usuário, consulta e incremento da memória de contagens de 10 bits.
- **Display View:** conversão numérica para BCD e seleção dos segmentos para senha, usuário e contagem.

A faixa da contagem é de 0 a 1023; não há proteção de saturação documentada. O circuito é um demonstrador didático, com senhas visíveis e sem criptografia, acionamento físico de fechadura ou validação em hardware.

## Autoria e créditos

**Desenvolvimento do circuito principal:** Jordano Paganini.

**Preparação da publicação, README e upload para o GitHub:** Codex, assistente da OpenAI. O circuito principal foi publicado sem alterações.

O modelo `CD4511.dig` foi disponibilizado pelo professor da disciplina e acompanha a simulação como dependência. A licença MIT cobre as contribuições de autoria de Jordano Paganini neste projeto; não altera direitos ou licenças de componentes de terceiros. O simulador Digital é um projeto independente de Helmut Neemann e não está incluído neste repositório.
