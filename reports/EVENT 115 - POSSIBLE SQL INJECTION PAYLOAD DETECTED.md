# EVENT 115 - POSSIBLE SQL INJECTION PAYLOAD DETECTED

## INFORMAÇÕES GERAIS

---

| ***DATA/HORA:*** | 25/02/2022 às 11:34 |
| --- | --- |
| ***SEVERIDADE:*** | Baixa |
| ***STATUS:*** | Encerrado |
| ***MITRE ATT&CK:*** | **Exploit Public-Facing Application -[T1190](https://attack.mitre.org/techniques/T1190/)** |

## DESCRIÇÃO

---

Identificado pelo SIEM tentativas de Injeção de Payload contendo Código SQL no Servidor Web (IP 172.16.17.18), provenientes do endereço IP 167.99.169.17.

![Detalhes do Evento de Segurança no SIEM.](EVENT%20115%20-%20POSSIBLE%20SQL%20INJECTION%20PAYLOAD%20DETECTE/imagem_2026-08-19_091835544.png)

Detalhes do Evento de Segurança no SIEM.

## INVESTIGAÇÃO

---

- ***ETAPA 1 - CONFIRMAÇÃO E IDENTIFICAÇÃO DO ATOR MALICIOSO***
    
    Foi realizada uma consulta na plataforma [VirusTotal](https://www.virustotal.com/gui/home/search), a qual associou o IP Identificado à tentativas de Phishing, confirmando a conduta **maliciosa**.
    
    ![Resultado da pesquisa do IP no VirusTotal.](EVENT%20115%20-%20POSSIBLE%20SQL%20INJECTION%20PAYLOAD%20DETECTE/imagem_2026-08-19_092237813.png)
    
    Resultado da pesquisa do IP no VirusTotal.
    
- ***ETAPA 2 - ANÁLISE DE LOGS***
    
    O Endereço IP Malicioso identificado no Evento de Segurança foi utilizado como filtro, sendo possível identificar 6 Logs.
    
    ![Logs do Endereço IP malicioso.](EVENT%20115%20-%20POSSIBLE%20SQL%20INJECTION%20PAYLOAD%20DETECTE/imagem_2026-08-19_092457692.png)
    
    Logs do Endereço IP malicioso.
    
    Tratam-se de Requisições HTTP das seguintes URL’s, que mais adiante serão analisadas com mais detalhes:
    
    | ***URL SOLICITADA:*** | ***STATUS:*** | ***RESPONSE SIZE:*** |
    | --- | --- | --- |
    | https://172.16.17.18/ | 200 — OK | 3547 |
    | https://172.16.17.18/search/?q=%27%20OR%20%271 | 500 — Server Error | 948 |
    | https://172.16.17.18/search/?q=%27 | 500 — Server Error | 948 |
    | https://172.16.17.18/search/?q=%27%20OR%20%27x%27%3D%27x | 500 — Server Error | 948 |
    | https://172.16.17.18/search/?q=1%27%20ORDER%20BY%203--%2B | 500 — Server Error | 948 |
    | https://172.16.17.18/search/?q=%22%20OR%201%20%3D%201%20--%20 | 500 — Server Error | 948 |
    
    No que diz respeito às URLs Solicitadas, o trecho *“/search/”*  indica a utilização de um campo de busca, o parâmetro *"?q="*  indica uma **busca (query) no banco de dados** e tudo que vem após isso, como *“%27%20OR%20%271”* é o que de fato foi consultado.
    
    Ocorre que, **todas essas consultas são tentativas de utilização de Código SQL** para manipulação direta do banco de dados do Servidor.
    
    Vejamos a conversão dos trechos das URLs em caracteres compreensíveis:
    
    | ***URL SOLICITADA:*** | ***TRECHOS TRADUZIDOS:*** |
    | --- | --- |
    | https://172.16.17.18/search/?q=**%27%20OR%20%271** | ‘ OR ‘ 1 |
    | https://172.16.17.18/search/?q=**%27** | ‘ |
    | https://172.16.17.18/search/?q=**%27%20OR%20%27x%27%3D%27x** | ‘ OR ‘x’=’x |
    | https://172.16.17.18/search/?q=**1%27%20ORDER%20BY%203--%2B** | 1’ ORDER BY 3 -- + |
    | https://172.16.17.18/search/?q=**%22%20OR%201%20%3D%201%20--%20** | OR 1 = 1 - -  -  |
    
    No que diz respeito aos Status, o primeiro Evento corresponde à requisição da página principal do Servidor Web e, ainda que possua código 200, indicando o sucesso, **não possui indícios de comportamento malicioso**.
    
    Já os demais Logs possuem código 500, indicando **erro no processamento por parte do Servidor.**
    
    Além disso, os Eventos maliciosos possuem o mesmo Tamanho de Resposta (948), evidenciando que **não houveram alterações nos dados**.
    
    Assim, é possível concluir que o ataque de **Injeção SQL não foi bem sucedido**.
    
    ![Requisição de URL de um dos Logs.](EVENT%20115%20-%20POSSIBLE%20SQL%20INJECTION%20PAYLOAD%20DETECTE/imagem_2026-08-19_125933587.png)
    
    Requisição de URL de um dos Logs.
    
    Por fim, levando em consideração o baixo grau de complexidade dos códigos SQL presentes nos Payloads, os User Agents constantes nos Logs e o período de tempo (cerca de 5 segundos), é possível concluir que trata-se de uma **tentativa de ataque manual**.
    
    ![User-Agent de um dos Logs.](EVENT%20115%20-%20POSSIBLE%20SQL%20INJECTION%20PAYLOAD%20DETECTE/image.png)
    
    User-Agent de um dos Logs.
    
- ***ETAPA 3 - CHECAGEM DE POSSÍVEL PENTESTING AUTORIZADO***
    
    Seguindo as instruções do Playbook fornecido pela plataforma, verifiquei a possibilidade de tratar-se de um Pentesting planejado, realizando uma uma busca no Sistema de E-mails utilizando como filtro o Endereço IP do Servidor Web (172.16.17.18) e seu Nome (WebServer1001).
    
    Assim, **não foram localizados e-mails informando previamente sobre a realização de Testes de Penetração** no Servidor, confirmando o caráter malicioso do Evento.
    
    ![Filtro pelo Endereço de Rede do Servidor Web](EVENT%20115%20-%20POSSIBLE%20SQL%20INJECTION%20PAYLOAD%20DETECTE/imagem_2026-08-19_093904168.png)
    
    Filtro pelo Endereço de Rede do Servidor Web
    
    ![Filtro pelo Nome do Servidor Web](EVENT%20115%20-%20POSSIBLE%20SQL%20INJECTION%20PAYLOAD%20DETECTE/imagem_2026-08-19_093944240.png)
    
    Filtro pelo Nome do Servidor Web
    

## CONCLUSÃO E MEDIDAS SUGERIDAS

---

Levando em consideração os fatos analisados, conclui-se que, trata-se de um Evento de **Baixa Severidade**, onde **não houve sucesso e comprometimento do Servidor Web** afetado. 

Não será escalado ao Time N2, seguindo as orientações estabelecidas no Playbook.

Recomenda-se:

- Criação e aplicação de **regra no Firewall de Borda para bloquear o IP Malicioso** (167.99.169.17).

### **LIÇÕES APRENDIDAS**

---

A análise do presente Evento só foi possível graças ao conhecimento prático do funcionamento de Injeções SQL, sendo possível prontamente verificar as informações pertinentes a validar o seu insucesso.