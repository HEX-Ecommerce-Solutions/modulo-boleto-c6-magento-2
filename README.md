# C6 Bank Boleto — boleto registrado no C6

Módulo de pagamento por boleto bancário registrado no C6 Bank, gerado pela API BaaS do banco.

| Campo | Valor |
| --- | --- |
| Módulo | `HEX_C6Boleto` |
| Versão | 1.0.0 |
| Método de pagamento | `c6boleto` |
| Banco/Adquirente | C6 Bank (API BaaS, SDK `hex/api-c6-bank`) |
| Compatibilidade | Magento_Sales, Magento_Payment, Magento_Checkout, Magento_Directory, Magento_Config |
| PHP | ≥ 7.4 |
| Licença | Comercial — ver LICENSE.txt |

## O que o módulo faz

- Registra o boleto no C6 Bank via API BaaS, usando o SDK `hex/api-c6-bank`.
- Gera a linha digitável e o PDF do boleto.
- Guarda no pedido a linha digitável (`boleto_line_code`) e o caminho do PDF (`boleto_pdf_href`).
- Classe de pagamento `HEX\C6Boleto\Model\Payment\C6Boleto`.
- Título no checkout: "Pagar com Boleto C6 Bank".
- Vem desabilitado por padrão (`active` = 0); precisa ser habilitado no admin.
- Não há endereço de host fixo no módulo; o endereço da API vive no SDK.

## Como o pagamento é confirmado

A confirmação é assíncrona, por tarefa de cron horária (expressão `0 * * * *`). O cron consulta o status do boleto junto ao C6 Bank e, quando o título está pago, emite a invoice automaticamente no pedido.

## Requisitos

- PHP ≥ 7.4.
- SDK `hex/api-c6-bank`.
- Módulos Magento: Magento_Sales, Magento_Payment, Magento_Checkout, Magento_Directory, Magento_Config.

## Instalação

O código é entregue em pacote ZIP e copiado para `app/code/HEX/C6Boleto/`. Depois, na raiz do Magento:

```bash
bin/magento module:enable HEX_C6Boleto
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

## Configuração

Caminho no admin: Lojas → Configuração → Sales → Payment Methods → grupo "C6 Bank Boleto - HEX Ecommerce".

| Campo no admin | O que é | Obrigatório? |
| --- | --- | --- |
| Enabled | Liga ou desliga o método de pagamento | Não |
| Title | Título exibido no checkout | Não |
| Client_id | Identificador do cliente na API do C6 Bank | Sim |
| Client_secret | Segredo do cliente na API do C6 Bank | Sim |
| Arquivo KEY | Chave privada usada no mTLS | Sim |
| Arquivo CRT | Certificado público usado no mTLS | Sim |
| Days due | Prazo de vencimento do boleto, em dias | Não |
| Instruction during checkout | Instrução exibida no checkout | Não |
| Minimum Order Total | Valor mínimo do pedido para o método | Não |
| Maximum Order Total | Valor máximo do pedido para o método | Não |
| Applicable Countries | Países em que o método aparece | Não |
| Specific Countries | Países específicos, quando a aplicação é restrita | Não |
| Sort Order | Ordem de exibição entre os métodos | Não |

O checkout exige que os quatro campos de endereço estejam preenchidos, além de taxvat/vatid para o pagador.

## Estorno e cancelamento

O módulo não implementa estorno. A baixa do boleto é manual, no banco ou no próprio PSP, e o reflexo no pedido precisa ser feito manualmente no Magento. Não há reversão automática.

## Solução de problemas

- **Boleto não muda de status no pedido** → o cron horário não está rodando ou está falhando → verificar se o cron do Magento está ativo e se a tarefa de atualização de status aparece na agenda.
- **Erro de autenticação na API** → `Client_id` ou `Client_secret` inválidos → conferir as credenciais no grupo de configuração do C6 Bank Boleto.
- **Erro de mTLS na comunicação** → arquivo KEY ou CRT ausente ou inválido → conferir os campos "Arquivo KEY" e "Arquivo CRT".
- **Método não aparece no checkout** → `active` está em 0 ou o total do pedido está fora de Minimum/Maximum Order Total → habilitar o método e revisar os limites de valor.
- **Boleto não é gerado ao finalizar o pedido** → dados de endereço ou taxvat/vatid incompletos no checkout → conferir o cadastro do cliente.

## Licença e suporte

Uso comercial proprietário; o texto da licença está em LICENSE.txt. Suporte: contato@hexcommerce.com.br.
