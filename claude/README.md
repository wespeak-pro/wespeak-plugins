# WeSpeak

Connect your hotel's WeSpeak workspace to ChatGPT or Claude. The plugin combines the WeSpeak customer MCP with a skill that explains how to use its tools, interpret their results, and carry out common hotel workflows.

## English

### What you can do

- Find guest conversations and read their message history.
- Review leads, funnel stages, commercial metrics, and recorded pixel conversions.
- Look up reservations recorded in WeSpeak Payments when that module is enabled.
- Review and update assistant knowledge, behavior, promotions, and hotel services when your role allows it.
- Manage conversations and lead stages, investigate assistant issues, and submit a report to WeSpeak operations when requested.
- Label conversations, edit contact details, add internal notes, archive conversations, and import contacts from a spreadsheet in batches, previewing each batch before anything is saved.
- Find instructions in the WeSpeak help center.

The available tools depend on your WeSpeak role and enabled modules. This is an operator tool for hotel teams with an existing WeSpeak account. It does not provide a general hotel booking service or access to another customer's workspace.

### Actions that affect guests and your hotel

The WeSpeak MCP server acts on your connected account. Before approving a reply, check the hotel, recipient and exact message. Check the selected template or promotion before deleting it. Explicitly request any changes, support reports or simulations.

- **Send a guest message.** `sendMessageToGuest` sends one real reply from the hotel's channel, using free text when the channel allows it or an approved WhatsApp template. You cannot recall the message. Sending pauses the assistant in that conversation. Meta may charge for template messages.
- **Submit or delete WhatsApp templates.** `createMessageTemplate` sends a template to Meta for review. `deleteMessageTemplate` permanently deletes it from WeSpeak and, if present, from Meta. Chats, campaigns and automations can no longer use it.
- **Change what guests see.** `managePromotion` immediately creates, replaces or deletes a hotel promotion. You can also pause or resume the assistant, adjust prices for future quotes, edit or remove hotel information and choose which services the assistant offers. Restoring a knowledge snapshot can overwrite later edits.
- **Update conversations and notify others.** Reassigning a chat can change which agents can see it. Marking a lead as won can send a purchase conversion event to Meta. Reporting an issue can open a support ticket and notify staff by email or in the app.
- **Run assistant tests.** Tests, error diagnosis and knowledge checks can send real emails or trigger booking or payment workflows if the hotel has configured them. For a read-only review, ask to inspect existing data without running a simulation.

### Connect your account

1. Install the plugin in your AI application's plugin directory, or import the preview package provided by WeSpeak. A preview package does not imply a public listing has been approved.
2. Open the plugin's connection settings and connect **WeSpeak**. Sign in through the WeSpeak authorization page with the account that has access to your hotel.
3. Your WeSpeak account needs MCP access enabled. Without it the sign-in itself completes, but WeSpeak stays disconnected or keeps asking you to sign in again: contact WeSpeak support if that happens.
4. Start a new conversation and select WeSpeak. First verify which workspace the connection identifies, then request a read-only task such as finding a help article.

The package supplies the public OAuth client ID; it contains no account password, API key, or access token. If your host asks for an OAuth client ID, use the connection details in the **WeSpeak MCP Connection** card, under **Settings** in WeSpeak. Leave the client secret blank and choose public-client authentication (`none`) where prompted.

For Claude Code, open `/mcp` after installing the plugin and authenticate the WeSpeak server. For Claude/Cowork, connect it in the plugin's **Connectors** tab. Installing the package does not complete account authorization.

For multiple WeSpeak accounts, use each account's connector URL from its own **WeSpeak MCP Connection** card and keep the connections separately named. A generic directory connection uses the organization in the authorized session; changing a username in a prompt does not change that authorization.

### Try it

- “Summarize this week's guest conversations and show the coverage of your analysis.”
- “Find open leads without activity for three days and suggest follow-up priorities.”
- “Review the assistant's current settings and suggest improvements without making changes.”

## Español

Conecta la cuenta de tu hotel en WeSpeak para revisar conversaciones, responder a los huéspedes, analizar resultados, dar seguimiento a oportunidades, etiquetar conversaciones, editar datos de contacto, agregar notas internas, importar contactos desde una hoja de cálculo y gestionar el conocimiento y la configuración del asistente según tus permisos.

Instala el plugin, conecta WeSpeak e inicia sesión con la cuenta de tu hotel. Necesitas tener habilitado el acceso MCP. En Claude/Cowork, completa la conexión en la pestaña **Connectors**; en Claude Code, utiliza `/mcp`. Si gestionas varias cuentas, utiliza las direcciones de conexión de la tarjeta **WeSpeak MCP Connection**, en **Configuración** dentro de WeSpeak, y verifica la cuenta antes de operar.

Ejemplos:

- “Resume las conversaciones de esta semana e indica qué parte pudiste revisar”.
- “Busca oportunidades abiertas sin actividad durante tres días y sugiere prioridades”.
- “Revisa la configuración del asistente y propone mejoras sin aplicar cambios”.

### Acciones que afectan a los huéspedes y al hotel

El servidor MCP de WeSpeak utiliza la cuenta que conectaste. Antes de aprobar una respuesta, verifica el hotel, el destinatario y el mensaje exacto. Comprueba qué plantilla o promoción seleccionaste antes de eliminarla. Solicita expresamente los cambios, los reportes a soporte y las simulaciones.

- **Enviar un mensaje a un huésped.** `sendMessageToGuest` envía una respuesta real desde el canal del hotel, con texto libre cuando el canal lo permite o con una plantilla de WhatsApp aprobada. El mensaje no se puede retirar y el asistente queda en pausa en esa conversación. Meta puede cobrar por los mensajes con plantilla.
- **Enviar o eliminar plantillas de WhatsApp.** `createMessageTemplate` envía una plantilla a Meta para que la revise. `deleteMessageTemplate` la elimina de forma permanente de WeSpeak y también de Meta si la plantilla aún está allí. Los chats, las campañas y las automatizaciones ya no podrán usarla.
- **Cambiar lo que ven los huéspedes.** `managePromotion` crea, reemplaza o elimina una promoción del hotel de inmediato. También puedes pausar o reactivar al asistente, ajustar los precios de futuras cotizaciones, editar o eliminar información del hotel y elegir los servicios que ofrece el asistente. Restaurar una versión anterior del conocimiento puede sobrescribir cambios posteriores.
- **Actualizar conversaciones y enviar avisos.** Reasignar un chat puede cambiar qué agentes lo ven. Marcar una oportunidad como ganada puede enviar un evento de conversión de compra a Meta. Reportar un problema puede abrir un ticket de soporte y avisar al equipo por correo o en el panel.
- **Probar al asistente.** Las pruebas, los diagnósticos y las verificaciones de conocimiento pueden enviar correos reales o activar procesos de reserva o pago configurados por el hotel. Para una revisión de solo lectura, solicita que se consulten los datos existentes sin ejecutar simulaciones.

## Português (Brasil)

Conecte a conta do seu hotel no WeSpeak para revisar conversas, responder aos hóspedes, analisar resultados, acompanhar oportunidades, etiquetar conversas, editar dados de contato, adicionar notas internas, importar contatos de uma planilha e gerenciar o conhecimento e as configurações do assistente conforme suas permissões.

Instale o plugin, conecte o WeSpeak e entre com a conta do seu hotel. O acesso MCP precisa estar habilitado. No Claude/Cowork, conclua a conexão na aba **Connectors**; no Claude Code, use `/mcp`. Se você gerencia várias contas, use os endereços de conexão do cartão **WeSpeak MCP Connection**, em **Configurações** no WeSpeak, e confira a conta antes de agir.

Exemplos:

- “Resuma as conversas desta semana e indique o alcance da análise”.
- “Encontre oportunidades abertas sem atividade há três dias e sugira prioridades”.
- “Revise as configurações do assistente e sugira melhorias sem aplicar alterações”.

### Ações que afetam os hóspedes e o hotel

O servidor MCP do WeSpeak usa a conta que você conectou. Antes de aprovar uma resposta, confira o hotel, o destinatário e a mensagem exata. Verifique qual modelo ou promoção você selecionou antes de excluir o item. Solicite explicitamente as alterações, os chamados de suporte e as simulações.

- **Enviar uma mensagem a um hóspede.** `sendMessageToGuest` envia uma resposta real pelo canal do hotel, com texto livre quando o canal permite ou com um modelo de mensagem do WhatsApp aprovado. O envio não pode ser desfeito e pausa o assistente nessa conversa. A Meta pode cobrar por mensagens enviadas com modelos.
- **Enviar ou excluir modelos do WhatsApp.** `createMessageTemplate` envia um modelo à Meta para análise. `deleteMessageTemplate` exclui o modelo permanentemente do WeSpeak e também da Meta, se ele ainda estiver lá. O modelo deixa de estar disponível em conversas, campanhas e automações.
- **Alterar o que os hóspedes veem.** `managePromotion` cria, substitui ou exclui uma promoção do hotel imediatamente. Você também pode pausar ou reativar o assistente, ajustar os preços das próximas cotações, editar ou excluir informações do hotel e escolher os serviços que o assistente oferece. Restaurar uma versão anterior do conhecimento pode sobrescrever alterações posteriores.
- **Atualizar conversas e enviar avisos.** Reatribuir uma conversa pode alterar quais agentes têm acesso a ela. Marcar uma oportunidade como ganha pode enviar um evento de conversão de compra à Meta. Relatar um problema pode abrir um chamado de suporte e avisar a equipe por e-mail ou pelo painel.
- **Testar o assistente.** Testes, diagnósticos e verificações de conhecimento podem enviar e-mails reais ou acionar fluxos de reserva ou pagamento configurados pelo hotel. Para uma análise somente de leitura, solicite a consulta dos dados existentes sem executar simulações.

## Support and service policies

- [WeSpeak](https://www.wespeak.pro/)
- [Support](https://www.wespeak.pro/docs/soporte/)
- [Privacy policy](https://www.wespeak.pro/avisodeprivacidad/)
- [Terms of service](https://www.wespeak.pro/terminosycondiciones/)

## Plugin source license

The plugin's skills and configuration files are available under the MIT License, copyright NextGen Conversations Corp (WeSpeak). [LICENSE](LICENSE) identifies the covered files and contains the full terms. Both distribution packages include this license.

Logos, icons, other images, and trademarks are excluded from the MIT grant. The license does not cover the WeSpeak platform, remote MCP implementation, hosted services, or other repository files. Access to WeSpeak still requires an authorized account and remains subject to the service policies above.

A preview package does not indicate directory approval or publication.
