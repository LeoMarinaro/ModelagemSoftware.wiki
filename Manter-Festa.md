* Para realizar essa operação, o cliente deve ter se cadastrado.

**Fluxo Principal**
| Cliente | Sistema |
| --- | --- |
| 1. O Cliente solicita a criação de uma nova festa; | 2. O sistema pergunta as informações da festa; |
| 3. O Cliente entra com as informações da festa e confirma; | 4. O sistema recebe as informações e salva a festa; |

* Se o cliente quiser buscar uma banda, ir para [Buscar Banda](https://github.com/LeoMarinaro/ModelagemSoftware/wiki/Buscar-Banda)

**Fluxo Alternativo - Cancelamento da Festa:**

| Cliente | Sistema |
| --- | --- |
| 1.1. O Cliente solicita o cancelamento da festa; | 1.2. O sistema pede a confirmação da alteração; |
| 1.3. O Cliente confirma; | 1.4. O sistema confirma o cancelamento e notifica o prestador caso haja um; |

**Fluxo Alternativo - Atualização da Festa:**

| Cliente | Sistema |
| --- | --- |
| 1.1.1. O Cliente solicita a alteração dos dados; | 1.1.2. O sistema pede a confirmação da alteração; |
| 1.1.3. O Cliente confirma; | 1.1.4. O sistema pergunta qual alteração será feita; |
| 1.1.5. O Cliente informa qual alteração será feita; | 1.1.6. O sistema pergunta o que será alterado; |
| 1.1.7. O Cliente informa a alteração; | 1.1.8. O sistema salva e pede a confirmação do prestador caso haja um; |

* O sistema vai esperar o prestador solicitado confirmar a alteração

