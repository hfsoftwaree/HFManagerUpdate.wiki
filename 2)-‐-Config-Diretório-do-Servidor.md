# Configurar diretório do servidor

Para configurar o diretório do(s) servidor(es), siga as etapas abaixo:

1. Clique em **Configuração**.
2. Selecione **Diretórios**.
3. Clique em **s1** ou no nome do servidor informado.
4. Com a tela **Configuração do servidor** aberta, preencha os campos:

   | Nº | Campo | O que informar |
   |----|-------|----------------|
   | 1 | Local do arquivo "Start.bat" | Caminho do arquivo **.bat** de inicialização do servidor |
   | 2 | Local do arquivo "Shutdown.bat" | Caminho do arquivo **.bat** de desligamento do servidor |
   | 3 | Caminho da pasta "Profile" | Caminho da pasta **profile** do servidor |
   | 4 | Caminho da pasta "Log" | Caminho da pasta **log** do servidor |
   | 5 | Local do executável do DayZ | Caminho onde está o executável do servidor |
   | 6 | Arquivos a serem movidos de "Profile" para "Logs" | Extensão dos arquivos a serem movidos |

5. Clique em **Salvar** para gravar as configurações.

> [!NOTE]
> - O arquivo `Shutdown.bat` pode ser criado automaticamente após o campo 5 ser preenchido. Para isso, clique no botão **Criar (shutdown.bat)**.
> - Recomenda-se renomear o executável de cada servidor para diferenciá-los entre si e do nome original. Exemplo: `DayZServer_x64.exe` para `DayZServer_x64S1.exe`.
> - No campo 6, informe as extensões no formato definido, **sem espaços**. Exemplo: `.log;.RPT;.mdb`

## Sobre os botões

| Botão | Função |
|-------|--------|
| **EXPORTAR** | Exporta as configurações atuais. |
| **IMPORTAR** | Importa configurações exportadas anteriormente. |
| **LIMPAR** | Limpa todos os campos. Antes de usar, recomenda-se **exportar** as configurações. |
| **CRIAR [SHUTDOWN.BAT]** | Cria o arquivo automaticamente, desde que o local do executável tenha sido configurado antes. |
| **VERIFICAR INTEGRIDADE** | Verifica a integridade dos arquivos do DayZ. |
| **SALVAR** | Salva os dados inseridos no formulário. |
| **RETORNAR** | Fecha o formulário atual. |

> [!IMPORTANT]
> Em **Verificar integridade**, se o servidor possui arquivos modificados na pasta `mpmission`, use a opção **Verificação parcial**: assim esses arquivos não serão afetados. A opção **Verificação total** substitui todos os arquivos pelos originais.
<br>
<img width="664" height="579" alt="configdiretorio" src="https://github.com/user-attachments/assets/495c0fd7-e736-441f-a3be-5be7570a947f" />
