# 303 - ACESSO DE UMA REGIÃO CLOUD NÃO AUTORIZADA

## INFORMAÇÕES GERAIS

---

| ***DATA/HORA:*** | 24/09/2024 às 08:21 |
| --- | --- |
| ***SEVERIDADE:*** | Baixa |
| ***STATUS:*** | Escalado ao N2 |
| ***MITRE ATT&CK:*** | **Brute Force - [T1110](https://attack.mitre.org/techniques/T1110/)
Valid Accounts - [T1078](https://attack.mitre.org/techniques/T1078/)** |

## DESCRIÇÃO

---

Identificado pelo SIEM múltiplas tentativas de acesso ao serviço de Nuvem (IP 52.15.206.21), em um curto espaço de tempo, provenientes de endereço de rede (IP 134.209.145.73) localizado em uma região não autorizada e utilizando as mesmas credenciais.

![Detalhes do Evento de Segurança no SIEM.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/imagem_2026-07-29_092236261.png)

Detalhes do Evento de Segurança no SIEM.

## INVESTIGAÇÃO

---

- ***ETAPA 1 - CONFIRMAÇÃO E IDENTIFICAÇÃO DO ATOR MALICIOSO***
    
    Foi realizada uma consulta na plataforma [VirusTotal](https://www.virustotal.com/gui/home/search), a qual associou o IP Identificado à tentativas de Bruteforce SSH, confirmando a conduta **maliciosa**.
    
    Adicionalmente, confirma-se sua localização geográfica: **Índia**.
    
    ![Resultado da pesquisa do IP no VirusTotal.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/imagem_2026-07-29_111644187.png)
    
    Resultado da pesquisa do IP no VirusTotal.
    
- ***ETAPA 2- ANÁLISE DE LOGS***
    
    O Endereço IP Malicioso identificado no Evento de Segurança foi utilizado como filtro, sendo possível identificar 50 Logs.
    
    ![Logs do Endereço IP malicioso.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/imagem_2026-07-29_120640082.png)
    
    Logs do Endereço IP malicioso.
    
    No entanto, **não foi possível analisar os Eventos em sua totalidade**, tendo em vista que, um erro na plataforma impediu a exibição dos disponíveis a partir da 3ª Página de Exibição, ainda que tentado recarregar a página e acessar em momento posterior.
    
    Ressalta-se que, em um cenário real, é imprescindível o acesso a todos os Registros, para garantir a confiabilidade da análise e sua conclusão. 
    
    Atenta-se ainda que, o Endereço de Destino dos Logs disponíveis é tão **somente o serviço de Nuvem.**
    
    ![Erro ao tentar acessar a 3ª Página de Logs em diante. ](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/image.png)
    
    Erro ao tentar acessar a 3ª Página de Logs em diante. 
    
    Os Eventos exibidos demonstram **múltiplas requisições POST HTTP de Login utilizando uma mesma credencial (test@letsdefend.io)**, podendo significar o **possível comprometimento de tal usuário**.  
    
    Ainda que evidenciado que o e-mail utilizado seja válido, **todas as conexões exibidas foram automaticamente bloqueadas pelo Firewall**, sendo consideradas suspeitas por provirem de uma região de nuvem não autorizada.
    
    ![Detalhes de um dos Logs detalhando a requisição HTTP POST.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/imagem_2026-07-29_122040588.png)
    
    Detalhes de um dos Logs detalhando a requisição HTTP POST.
    
- ***ETAPA 2 - ANÁLISE DO SERVIDOR EM NUVEM***
    
    Levando em consideração a obscuridade de alguns dos Logs por conta do problema no LetsDefend, opta-se pela verificação do Servidor afetado pelo Evento.
    
    ![Análise do Servidor em Nuvem afetado.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/imagem_2026-07-29_125527607.png)
    
    Análise do Servidor em Nuvem afetado.
    
    Aqui, **não foram identificados Eventos de Rede que correspondessem ao Evento de Segurança do SIEM, ou que indicassem o seu comprometimento.**
    
    ![Filtro de “IP de Origem” aplicado.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/imagem_2026-07-29_125338211.png)
    
    Filtro de “IP de Origem” aplicado.
    
- ***ETAPA 3 - ANÁLISE DO E-MAIL UTILIZADO NO ACESSO***
    
    Também foi realizada uma análise em busca da credencial utilizada no acesso, a qual identificou um e-mail da equipe de Cyber Threat Intelligence destinado à equipe SOC, enviado em 22/09/2024 (2 dias antes do ataque).
    
    ![E-mail da equipe de Cyber Threat Intelligence destinado à Equipe SOC.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/image%201.png)
    
    E-mail da equipe de Cyber Threat Intelligence destinado à Equipe SOC.
    
    Trata-se de um alerta informando o **comprometimento das credenciais utilizadas no ataque (test@letsdefend.io).** 
    
    ![Corpo do E-mail contendo as informações das Credenciais comprometidas.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/image%202.png)
    
    Corpo do E-mail contendo as informações das Credenciais comprometidas.
    
    Ainda, **são sugeridas algumas medidas a fim de se mitigar os riscos** associados a esse comprometimento.
    
    ![Corpo do E-mail contendo as Medidas de Mitigação.](303%20-%20ACESSO%20DE%20UMA%20REGI%C3%83O%20CLOUD%20N%C3%83O%20AUTORIZADA/image%203.png)
    
    Corpo do E-mail contendo as Medidas de Mitigação.
    

## CONCLUSÃO E MEDIDAS SUGERIDAS

---

A falta de acesso à totalidade dos Logs impede a verificação de, se além do Serviço de Nuvem, outros sistemas foram afetados pelo ataque.

Tal Evento se desencadeou pela demora na implementação das medidas sugeridas pelo Time de CTI (evento ocorreu 2 dias após o recebimento do e-mail).

Levando em consideração os fatos analisados, conclui-se que, o Evento possui **Baixa Severidade**, porém opta-se pela sua escalação ao Time N2 para a aplicação das devidas medidas de segurança recomendadas pelo Time de CTI:

- **Bloqueio imediato da conta associada ao e-mail** (onde, no próximo acesso, deverá ser solicitada a troca da senha), além da **revogação de todas as sessões ativas**.
- **Aplicação de uma política de senhas robusta** (contendo pelo menos 12 caracteres, letras maiúsculas e minúsculas, números, caracteres especiais e bloqueio de reutilização de senhas antigas).

### **LIÇÕES APRENDIDAS**

---

Ressalta-se a **importância da rápida implementação das medidas sugeridas pelo Time de CTI, assim que recebidas**, a fim de se mitigar eventos que possam ser desencadeados pela falta de sua aplicação.