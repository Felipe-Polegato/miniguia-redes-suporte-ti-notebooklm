# Miniguia de Redes e Suporte de TI com NotebookLM

![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![DIO](https://img.shields.io/badge/projeto-DIO-blue)
![NotebookLM](https://img.shields.io/badge/ferramenta-NotebookLM-orange)
![Área](https://img.shields.io/badge/área-Infraestrutura%20de%20TI-purple)

## Sumário

* [Sobre o projeto](#-sobre-o-projeto)
* [Contexto](#-contexto)
* [Objetivos de estudo](#-objetivos-de-estudo)
* [Ferramentas utilizadas](#-ferramentas-utilizadas)
* [Curadoria de fontes](#-curadoria-de-fontes)
* [Metodologia](#-metodologia)
* [Engenharia de prompts](#-engenharia-de-prompts)
* [Cicatrizes e dificuldades](#-cicatrizes-e-dificuldades)
* [Miniguia de estudo](#-miniguia-de-estudo)
* [Glossário](#-glossário)
* [Troubleshooting](#-troubleshooting)
* [Prompts reutilizáveis](#-prompts-reutilizáveis)
* [Conclusão](#-conclusão)

---

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático do **Bootcamp Bradesco: GenAI, Dados & Cyber — DIO**.

A proposta consiste em utilizar Inteligência Artificial como uma ferramenta de aprendizagem ativa, combinando:

* Curadoria de fontes confiáveis;
* Organização do conhecimento;
* Engenharia de prompts;
* Análise crítica das respostas da IA;
* Documentação do processo de aprendizagem;
* Criação de um caderno temático no NotebookLM.

O tema escolhido foi **Fundamentos de Redes e Suporte de TI**, com foco em conhecimentos importantes para profissionais iniciantes nas áreas de suporte técnico, help desk e infraestrutura.

---

## Contexto

Redes de computadores estão presentes em praticamente todas as organizações. Computadores, servidores, impressoras, telefones IP e outros dispositivos precisam se comunicar corretamente para que os usuários consigam acessar sistemas, arquivos e a internet.

Para um profissional de suporte, não basta apenas executar comandos. É necessário compreender como os componentes da rede se relacionam e seguir uma sequência lógica para identificar falhas.

Este caderno temático foi criado para estudar os seguintes assuntos:

* Redes de computadores;
* Modelo TCP/IP;
* Endereçamento IP;
* DNS;
* DHCP;
* Gateway;
* Active Directory;
* Suporte técnico N1;
* Diagnóstico e resolução de problemas;
* Comandos básicos de rede no Windows.

---

## Objetivos de estudo

Os principais objetivos deste projeto são:

1. Compreender os fundamentos de uma rede de computadores.
2. Entender a função dos protocolos TCP e IP.
3. Diferenciar endereço IP, máscara de sub-rede, gateway e DNS.
4. Entender como o DHCP configura dispositivos automaticamente.
5. Compreender o funcionamento básico do Active Directory.
6. Conhecer comandos utilizados no diagnóstico de redes.
7. Criar uma sequência lógica de troubleshooting.
8. Utilizar IA sem abandonar a verificação das fontes.
9. Produzir um material de revisão para entrevistas e atividades profissionais.

---

## Ferramentas utilizadas

* **NotebookLM:** análise das fontes e geração de respostas fundamentadas;
* **GitHub:** versionamento e publicação do projeto;
* **Markdown:** organização do README;
* **Documentação Microsoft Learn:** conteúdos sobre Windows Server, redes, DHCP e Active Directory;
* **Cloudflare Learning Center:** conteúdo introdutório sobre DNS;
* **Cisco:** materiais relacionados aos fundamentos de redes.

---

## Curadoria de fontes

Foram escolhidas fontes abertas, técnicas e relacionadas diretamente ao conteúdo estudado.

### 1. Principais componentes de rede — Microsoft Learn

Apresenta os principais componentes envolvidos em uma infraestrutura de rede baseada em Windows, incluindo TCP/IP, DNS e DHCP.

🔗 https://learn.microsoft.com/pt-br/windows-server/networking/core-network-guide/core-network-guide

### 2. Infraestrutura de rede do Windows Server — Microsoft Learn

Roteiro de aprendizagem sobre implementação e gerenciamento de serviços como DNS, DHCP e gerenciamento de endereços IP.

🔗 https://learn.microsoft.com/pt-br/training/paths/windows-server-network-infrastructure/

### 3. Visão geral do Active Directory Domain Services — Microsoft Learn

Explica como o Active Directory organiza e disponibiliza informações sobre usuários, computadores, grupos e outros objetos de uma rede.

🔗 https://learn.microsoft.com/pt-br/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

### 4. O que é DNS? — Cloudflare Learning Center

Explica como o DNS transforma nomes de domínio em endereços IP e permite que os dispositivos encontrem recursos na internet.

🔗 https://www.cloudflare.com/pt-br/learning/dns/what-is-dns/

### 5. Networking Fundamentals — Cisco

Material introdutório sobre redes, dispositivos de comunicação, switches, roteadores, gateways e firewalls.

🔗 https://www.cisco.com/c/dam/global/fi_fi/assets/docs/SMB_University_120307_Networking_Fundamentals.pdf

### Critérios usados na seleção

As fontes foram escolhidas considerando:

* Autoridade técnica da instituição;
* Disponibilidade gratuita;
* Relação direta com o tema;
* Clareza das explicações;
* Possibilidade de utilização no NotebookLM;
* Presença de exemplos técnicos.

---

## Metodologia

O estudo foi organizado em cinco etapas.

### Etapa 1 — Definição do tema

Escolhi fundamentos de redes e suporte de TI por serem conhecimentos essenciais para profissionais iniciantes em infraestrutura.

### Etapa 2 — Curadoria das fontes

Pesquisei materiais de empresas e instituições reconhecidas, priorizando documentações oficiais e conteúdos técnicos.

### Etapa 3 — Upload no NotebookLM

As páginas e documentos selecionados foram adicionados como fontes de um novo caderno temático.

### Etapa 4 — Criação e refinamento dos prompts

Foram testadas perguntas abertas, perguntas com contexto, simulações práticas, comparações e solicitações de respostas fundamentadas.

### Etapa 5 — Validação e consolidação

As respostas foram comparadas com as fontes originais. Os principais conceitos foram organizados neste miniguia.

---

# Engenharia de prompts

## Prompt 1 — Explicação inicial

```text
Explique o que é uma rede de computadores usando uma linguagem simples para uma pessoa que está iniciando na área de suporte de TI.
```

### Resultado observado

O NotebookLM apresentou uma definição acessível, explicando que uma rede permite a comunicação e o compartilhamento de recursos entre diferentes dispositivos.

### Limitação

A resposta ficou genérica e apresentou poucos exemplos relacionados ao ambiente corporativo.

### Prompt melhorado

```text
Com base exclusivamente nas fontes adicionadas, explique o que é uma rede de computadores para um profissional iniciante em suporte de TI. Apresente exemplos de uma empresa e cite quais fontes sustentam a explicação.
```

### Melhoria obtida

A resposta passou a relacionar redes com computadores, servidores, switches, roteadores, impressoras e compartilhamento de arquivos.

---

## Prompt 2 — TCP/IP

```text
O que é TCP/IP?
```

### Limitação

A pergunta era muito ampla. A resposta apresentou conceitos corretos, mas não explicou claramente a diferença entre TCP e IP.

### Prompt melhorado

```text
Explique separadamente as funções do TCP e do IP. Depois, mostre como os dois trabalham juntos durante o acesso de um computador a um servidor. Utilize uma analogia e indique as fontes usadas.
```

### Melhoria obtida

A explicação ficou mais organizada:

* O IP foi relacionado ao endereçamento e encaminhamento dos pacotes;
* O TCP foi relacionado à entrega confiável e ordenada;
* A analogia ajudou na compreensão do processo.

---

## Prompt 3 — DNS e DHCP

```text
Explique DNS e DHCP.
```

### Limitação

A primeira resposta explicou os dois serviços, mas não destacou adequadamente a diferença entre eles.

### Prompt melhorado

```text
Compare DNS e DHCP em uma tabela contendo: finalidade, informações fornecidas, momento em que são utilizados, exemplo prático e consequência de uma falha.
```

### Resultado consolidado

| Serviço | Função principal                              | Exemplo                                             |
| ------- | --------------------------------------------- | --------------------------------------------------- |
| DNS     | Traduz nomes em endereços IP                  | Localizar o IP relacionado a um domínio             |
| DHCP    | Fornece configurações de rede automaticamente | Entregar IP, máscara, gateway e DNS a um computador |

---

## Prompt 4 — Active Directory

```text
Explique o Active Directory.
```

### Limitação

A resposta trouxe termos como domínio, floresta, controlador de domínio e unidade organizacional sem explicar cada conceito.

### Prompt melhorado

```text
Explique o Active Directory para um analista de suporte iniciante. Defina domínio, controlador de domínio, usuário, grupo e unidade organizacional. Depois, apresente três atividades que um profissional de suporte pode executar no ambiente.
```

### Melhoria obtida

O conteúdo passou a apresentar exemplos práticos, como:

* Criar ou localizar usuários;
* Redefinir senhas;
* Desbloquear contas;
* Adicionar usuários a grupos;
* Organizar objetos em unidades organizacionais.

---

## Prompt 5 — Troubleshooting

```text
Um usuário está sem internet. Como resolver?
```

### Limitação

A resposta inicial apresentou várias possibilidades ao mesmo tempo, sem uma ordem clara de verificação.

### Prompt melhorado

```text
Crie um procedimento de troubleshooting em ordem lógica para o seguinte cenário: um computador Windows está conectado à rede, mas não consegue acessar a internet. Para cada etapa, informe o comando utilizado, o resultado esperado e a possível ação corretiva.
```

### Melhoria obtida

A resposta foi organizada desde as verificações mais simples até as mais avançadas, evitando mudanças aleatórias na configuração.

---

# Cicatrizes e dificuldades

## 1. Respostas muito genéricas

Perguntas curtas como “O que é DNS?” geraram respostas introdutórias, mas pouco relacionadas ao trabalho de suporte.

### Solução

Adicionar ao prompt:

* Público-alvo;
* Cenário;
* Formato da resposta;
* Nível de profundidade;
* Obrigatoriedade de utilizar as fontes.

---

## 2. Excesso de termos técnicos

Algumas respostas apresentaram muitos termos sem explicação.

### Solução

Solicitar uma estrutura progressiva:

```text
Explique primeiro de maneira simples, depois apresente a definição técnica e finalize com um exemplo prático.
```

---

## 3. Ausência de sequência lógica

Em cenários de troubleshooting, a IA sugeriu várias ações sem definir prioridades.

### Solução

Solicitar explicitamente:

```text
Organize as ações da mais simples e menos invasiva para a mais avançada.
```

---

## 4. Mistura entre informações das fontes e conhecimento externo

Em algumas perguntas, a IA poderia complementar a resposta com informações que não estavam claramente presentes nas fontes.

### Solução

Utilizar instruções como:

```text
Responda somente com base nas fontes fornecidas. Quando uma informação não estiver disponível, declare que as fontes não são suficientes.
```

---

## 5. Respostas corretas, mas pouco aplicáveis

Uma definição pode estar tecnicamente correta sem ajudar na resolução de um problema real.

### Solução

Solicitar sempre:

* Exemplo corporativo;
* Possível falha;
* Sintoma percebido pelo usuário;
* Comando de diagnóstico;
* Ação corretiva.

---

# Miniguia de estudo

## 1. Redes de computadores

Uma rede de computadores é formada por dispositivos conectados que conseguem trocar informações e compartilhar recursos.

Entre os dispositivos de uma rede estão:

* Computadores;
* Servidores;
* Switches;
* Roteadores;
* Access points;
* Impressoras;
* Telefones IP;
* Firewalls.

Em uma empresa, a rede permite que os usuários acessem sistemas, arquivos compartilhados, impressoras e serviços de internet.

---

## 2. LAN e WAN

### LAN

LAN significa **Local Area Network**.

É uma rede limitada a uma área menor, como:

* Casa;
* Escritório;
* Escola;
* Prédio;
* Unidade de uma empresa.

### WAN

WAN significa **Wide Area Network**.

É uma rede que conecta locais geograficamente distantes. A internet é o exemplo mais conhecido de uma WAN.

---

## 3. TCP/IP

TCP/IP é um conjunto de protocolos utilizado na comunicação entre dispositivos.

### IP

O Internet Protocol é responsável por:

* Identificar origem e destino;
* Trabalhar com endereços IP;
* Encaminhar pacotes pela rede.

O IP não garante, sozinho, que todos os dados chegarão corretamente.

### TCP

O Transmission Control Protocol é responsável por:

* Estabelecer uma conexão;
* Controlar a transmissão;
* Organizar os dados;
* Identificar perdas;
* Solicitar retransmissões;
* Entregar os dados na sequência correta.

### Analogia

O IP funciona como o endereço colocado em uma encomenda. O TCP atua como um serviço que verifica se todas as partes da encomenda chegaram corretamente.

---

## 4. Endereço IP

O endereço IP identifica logicamente um dispositivo em uma rede.

Exemplo de IPv4:

```text
192.168.1.25
```

Um dispositivo geralmente precisa das seguintes informações:

```text
Endereço IP: 192.168.1.25
Máscara:     255.255.255.0
Gateway:     192.168.1.1
DNS:         192.168.1.10
```

Essas configurações podem ser inseridas manualmente ou recebidas automaticamente por DHCP.

---

## 5. Máscara de sub-rede

A máscara ajuda a identificar qual parte do endereço representa a rede e qual parte representa o dispositivo.

Exemplo:

```text
IP:      192.168.1.25
Máscara: 255.255.255.0
```

Nesse cenário, dispositivos com endereços como `192.168.1.30` e `192.168.1.50` provavelmente pertencem à mesma rede local.

---

## 6. Gateway padrão

O gateway é o equipamento que permite a comunicação com outras redes.

Em uma rede doméstica ou empresarial pequena, normalmente o roteador exerce essa função.

Um computador pode conseguir se comunicar com outros dispositivos locais e, ao mesmo tempo, ficar sem internet caso o gateway esteja incorreto ou indisponível.

---

## 7. DNS

DNS significa **Domain Name System**.

Sua função é traduzir nomes compreensíveis por pessoas em endereços IP utilizados pelos dispositivos.

Exemplo simplificado:

```text
Usuário informa um domínio
            ↓
Computador consulta o servidor DNS
            ↓
DNS informa o endereço IP
            ↓
Computador acessa o servidor correspondente
```

### Sintoma de possível problema de DNS

O computador consegue acessar um endereço IP, mas não consegue acessar um site utilizando o nome.

Exemplo de teste:

```powershell
ping 8.8.8.8
```

Se funcionar, testar:

```powershell
nslookup microsoft.com
```

Se a resolução falhar, o problema pode estar relacionado ao DNS.

---

## 8. DHCP

DHCP significa **Dynamic Host Configuration Protocol**.

Ele fornece automaticamente informações de rede aos dispositivos, como:

* Endereço IP;
* Máscara;
* Gateway;
* Servidor DNS;
* Tempo de concessão do endereço.

### Processo DORA

O funcionamento básico do DHCP pode ser representado pelo processo DORA:

1. **Discover:** o cliente procura um servidor DHCP;
2. **Offer:** o servidor oferece uma configuração;
3. **Request:** o cliente solicita a configuração oferecida;
4. **Acknowledge:** o servidor confirma a concessão.

### Possível sinal de falha

Um endereço iniciado por `169.254` pode indicar que o computador não conseguiu obter uma configuração válida do DHCP.

---

## 9. Switch e roteador

### Switch

O switch conecta dispositivos dentro de uma mesma rede local.

Exemplos:

* Computadores;
* Servidores;
* Impressoras;
* Access points.

### Roteador

O roteador conecta redes diferentes e escolhe os caminhos utilizados pelos pacotes.

De maneira resumida:

```text
Switch → comunicação dentro da rede local
Roteador → comunicação entre redes diferentes
```

---

## 10. Active Directory

O Active Directory Domain Services é um serviço utilizado para armazenar e organizar informações relacionadas aos objetos de uma rede.

Esses objetos podem incluir:

* Usuários;
* Computadores;
* Grupos;
* Impressoras;
* Servidores;
* Políticas.

### Domínio

Estrutura administrativa que reúne usuários, computadores e outros recursos.

### Controlador de domínio

Servidor que executa os serviços relacionados ao domínio e participa da autenticação dos usuários.

### Unidade organizacional

Estrutura utilizada para organizar objetos de acordo com departamento, localização ou função.

Exemplo:

```text
empresa.local
│
├── Usuários
├── Computadores
├── Financeiro
├── Recursos Humanos
└── Tecnologia da Informação
```

### Atividades comuns de suporte

* Redefinição de senha;
* Desbloqueio de conta;
* Criação de usuário;
* Inclusão em grupos;
* Verificação de permissões;
* Movimentação de objetos entre unidades organizacionais.

---

# Comandos básicos

## Visualizar a configuração de rede

```powershell
ipconfig
```

Informações detalhadas:

```powershell
ipconfig /all
```

---

## Liberar e renovar o endereço DHCP

```powershell
ipconfig /release
ipconfig /renew
```

---

## Limpar o cache DNS

```powershell
ipconfig /flushdns
```

---

## Testar conectividade

```powershell
ping 127.0.0.1
ping 192.168.1.1
ping 8.8.8.8
ping microsoft.com
```

Cada teste possui uma finalidade:

| Teste            | Finalidade                            |
| ---------------- | ------------------------------------- |
| `ping 127.0.0.1` | Testar a pilha TCP/IP local           |
| `ping gateway`   | Testar a comunicação com a rede local |
| `ping 8.8.8.8`   | Testar a saída para outra rede        |
| `ping domínio`   | Testar conectividade e resolução DNS  |

---

## Consultar o DNS

```powershell
nslookup microsoft.com
```

---

## Visualizar o caminho até um destino

```powershell
tracert microsoft.com
```

---

## Visualizar conexões e portas

```powershell
netstat -ano
```

---

## Testar informações do computador

```powershell
hostname
whoami
```

---

# Troubleshooting

## Cenário: usuário sem acesso à internet

### Etapa 1 — Entender o problema

Perguntar:

* O problema ocorre apenas nesse computador?
* Outros usuários estão sem internet?
* O cabo está conectado?
* O Wi-Fi está conectado?
* O problema começou após alguma alteração?
* O usuário consegue acessar recursos internos?

### Etapa 2 — Verificar a conexão física

Analisar:

* Cabo de rede;
* Conector;
* Porta do switch;
* Ícone de rede;
* Wi-Fi;
* Luzes do equipamento.

### Etapa 3 — Verificar a configuração

Executar:

```powershell
ipconfig /all
```

Conferir:

* Endereço IP;
* Máscara;
* Gateway;
* DNS;
* DHCP habilitado.

### Etapa 4 — Testar a pilha local

```powershell
ping 127.0.0.1
```

### Etapa 5 — Testar o gateway

```powershell
ping 192.168.1.1
```

O endereço deve ser substituído pelo gateway real.

### Etapa 6 — Testar um endereço externo

```powershell
ping 8.8.8.8
```

### Etapa 7 — Testar o DNS

```powershell
nslookup microsoft.com
```

### Etapa 8 — Renovar a configuração

```powershell
ipconfig /release
ipconfig /renew
```

### Etapa 9 — Limpar o cache DNS

```powershell
ipconfig /flushdns
```

### Etapa 10 — Registrar a solução

O chamado deve conter:

* Problema relatado;
* Testes executados;
* Resultados encontrados;
* Causa identificada;
* Ação aplicada;
* Confirmação do usuário.

---

# Glossário

| Conceito               | Definição                                                                       |
| ---------------------- | ------------------------------------------------------------------------------- |
| Active Directory       | Serviço de diretório utilizado para organizar e administrar objetos de uma rede |
| Controlador de domínio | Servidor responsável por serviços relacionados a um domínio                     |
| DHCP                   | Protocolo que fornece configurações de rede automaticamente                     |
| DNS                    | Sistema que relaciona nomes de domínio a endereços IP                           |
| Domínio                | Estrutura administrativa que reúne usuários, computadores e recursos            |
| Firewall               | Mecanismo que controla o tráfego de rede de acordo com regras                   |
| Gateway                | Equipamento ou endereço utilizado para acessar outras redes                     |
| IP                     | Protocolo e endereço lógico utilizado na comunicação                            |
| LAN                    | Rede de área local                                                              |
| Máscara de sub-rede    | Informação que separa a parte de rede e a parte de host de um IP                |
| Pacote                 | Unidade de dados transmitida por uma rede                                       |
| Ping                   | Comando utilizado para realizar testes básicos de conectividade                 |
| Porta                  | Identificador lógico associado a um serviço de rede                             |
| Roteador               | Equipamento que encaminha dados entre redes                                     |
| Switch                 | Equipamento que conecta dispositivos em uma rede local                          |
| TCP                    | Protocolo de transporte orientado à conexão e à entrega confiável               |
| Troubleshooting        | Processo sistemático de identificação e correção de falhas                      |
| Unidade organizacional | Estrutura usada para organizar objetos no Active Directory                      |
| WAN                    | Rede que cobre áreas geográficas extensas                                       |

---

# Prompts reutilizáveis

## Explicação progressiva

```text
Com base somente nas fontes adicionadas, explique [CONCEITO] em três níveis:

1. Explicação simples para iniciantes;
2. Definição técnica;
3. Exemplo em um ambiente corporativo.

Ao final, informe quais fontes foram utilizadas.
```

## Comparação

```text
Compare [CONCEITO A] e [CONCEITO B] em uma tabela com função, características, diferenças, exemplos e possíveis falhas.
```

## Cenário prático

```text
Crie um cenário realista no qual um analista de suporte precise utilizar [CONCEITO]. Apresente o problema, os sintomas, o diagnóstico, os comandos e a solução.
```

## Troubleshooting

```text
Crie um procedimento de troubleshooting para [PROBLEMA]. Organize as verificações da mais simples e menos invasiva para a mais avançada. Para cada etapa, informe o objetivo, o comando, o resultado esperado e a ação corretiva.
```

## Revisão para entrevista

```text
Crie dez perguntas de entrevista para uma vaga de suporte de TI sobre [ASSUNTO]. Aguarde minha resposta antes de mostrar o gabarito. Depois, avalie minha resposta e explique como melhorá-la.
```

## Criação de flashcards

```text
Crie 15 flashcards sobre [ASSUNTO]. Na frente, coloque uma pergunta curta. No verso, apresente uma resposta objetiva e um exemplo prático.
```

## Simulado

```text
Crie um simulado com dez questões sobre [ASSUNTO], contendo perguntas de múltipla escolha e situações práticas. Não mostre as respostas antes que eu conclua.
```

## Identificação de lacunas

```text
Analise meu resumo sobre [ASSUNTO] e identifique conceitos incorretos, informações ausentes e pontos que precisam ser aprofundados. Fundamente a correção nas fontes.
```

## Restrição às fontes

```text
Responda exclusivamente com base nas fontes adicionadas ao caderno. Não utilize conhecimentos externos. Quando as fontes forem insuficientes, informe claramente a limitação.
```

---

# Principais aprendizados

Durante o projeto, percebi que a qualidade da resposta da IA depende diretamente da qualidade da pergunta e das fontes utilizadas.

Prompts genéricos geram respostas genéricas. Quando o contexto, o público-alvo, o formato e os critérios são definidos, a resposta se torna mais útil.

Também aprendi que a Inteligência Artificial não substitui o pensamento crítico. É necessário comparar as respostas com as fontes, identificar possíveis simplificações e verificar se a explicação realmente se aplica ao cenário estudado.

---

# Conclusão

A construção deste caderno temático ajudou a consolidar conhecimentos fundamentais sobre redes e suporte de TI.

Além do conteúdo técnico, o projeto possibilitou praticar curadoria de fontes, engenharia de prompts, documentação, troubleshooting e uso responsável da Inteligência Artificial.

O material poderá ser reutilizado em futuras revisões, estudos para entrevistas e preparação para atividades profissionais relacionadas a suporte técnico e infraestrutura.

---

## Autor

Desenvolvido por **Felipe Polegato** como parte de um desafio de projeto do **Bootcamp Bradesco: GenAI, Dados & Cyber — DIO**.

## 🔗 Conecte-se comigo

* LinkedIn: www.linkedin.com/in/felipepolegato

---

⭐ Caso este conteúdo tenha sido útil, considere deixar uma estrela no repositório.
