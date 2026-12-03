# Phishing Awareness Lab

Primeiro projeto de portfólio para o bootcamp Santander Cibersegurança da DIO. O laboratório apresenta um caso fictício de phishing para praticar a identificação de sinais de alerta, a verificação de mensagens e a proteção de contas.

## Experimente o laboratório

1. Baixe ou copie os arquivos para uma pasta. Mantenha `index.html` e `style.css` juntos.
2. Abra `index.html` com dois cliques. Basta um navegador, inclusive sem conexão com a internet.
3. Compare os trechos do aviso fictício com o domínio esperado da **Estação Ipê**. Selecione os números para localizar as anotações. Pelo teclado, use **Tab** e **Enter**.
4. Leia **Como agir** e pratique com o [checklist de segurança](CHECKLIST.md).

A página é feita em HTML e CSS. Os marcadores navegam apenas dentro do próprio documento. Os domínios de exemplo aparecem como texto e usam sufixos reservados para fins especiais. A demonstração não contém cópias de telas de autenticação, formulários, JavaScript, rastreamento ou envio de dados. [Lista de domínios de uso especial da IANA](https://www.iana.org/assignments/special-use-domain-names/special-use-domain-names.xhtml).

## Phishing e engenharia social

**Engenharia social** é a manipulação de pessoas para que revelem informações ou executem ações que favoreçam uma fraude. Quem aplica o golpe pode explorar confiança em uma marca, autoridade, medo ou urgência.

**Phishing** é uma forma de engenharia social em que uma comunicação fraudulenta tenta levar alguém a compartilhar informações, aprovar um acesso, abrir um anexo perigoso ou realizar um pagamento. Pode aparecer em e-mails, SMS e aplicativos de mensagens. [CERT.br — Golpes e fraudes](https://cartilha.cert.br/fasciculos/).

No caso da Estação Ipê, o domínio do remetente e o destino diferem do domínio esperado. O prazo curto reduz o tempo para refletir, e o pedido de código de verificação envolve um segredo que pode autorizar um acesso. A aparência de uma mensagem, incluindo logotipo e boa escrita, é insuficiente para confirmar sua origem. A confirmação deve ocorrer por um canal oficial que você já conhece.

## Kali Linux e SEToolkit

- **Kali Linux** é uma distribuição Linux baseada no Debian que reúne ferramentas para auditoria de segurança, testes de intrusão autorizados e perícia digital. Uma distribuição reúne o sistema e os programas que ajudam a usá-lo para uma finalidade. [Documentação do Kali Linux](https://www.kali.org/docs/introduction/what-is-kali-linux/).
- **Social-Engineer Toolkit (SET ou SEToolkit)** é uma ferramenta de código aberto voltada a avaliações autorizadas de engenharia social. No contexto de segurança, uma avaliação com escopo definido pode ajudar uma equipe a medir como mensagens suspeitas são reconhecidas e reportadas. [Descrição do SET na documentação do Kali](https://www.kali.org/tools/set/).

Este projeto aborda as duas ferramentas conceitualmente. A atividade prática consiste em analisar anotações em uma página estática.

## Prevenção e proteção de contas

- **Confirme por outro canal.** Abra o app oficial, use um favorito confiável ou procure um contato oficial já conhecido. O cadeado e o HTTPS indicam uma conexão criptografada, mas sites fraudulentos também podem usar HTTPS.
- **Use senhas longas e exclusivas.** Um gerenciador pode gerar e armazenar uma senha diferente para cada serviço.
- **Ative a autenticação multifator (MFA).** Use chaves de acesso (*passkeys*) ou chaves de segurança compatíveis quando disponíveis. Elas oferecem resistência a phishing. Códigos temporários também adicionam proteção, mas podem ser pedidos por um golpista. Recuse notificações de acesso que você não iniciou.
- **Mantenha o navegador, o sistema e os aplicativos atualizados.** Use o canal de denúncia do aplicativo, da escola ou da organização quando encontrar uma mensagem suspeita.

Se você compartilhou uma senha, abra o serviço pelo endereço oficial, troque a senha e encerre sessões desconhecidas ou todas as outras sessões, se o serviço oferecer essa opção. Troque a mesma senha em outros serviços em que ela foi reutilizada. Se você compartilhou um código ou aprovou um acesso indevido, revise também os métodos de recuperação e procure o suporte oficial. [CERT.br — Autenticação](https://cartilha.cert.br/fasciculos/autenticacao/fasciculo-autenticacao-alta.pdf) · [CISA — MFA resistente a phishing](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf).

## Arquivos do projeto

| Arquivo | O que você encontra nele |
| --- | --- |
| `README.md` | Apresentação, conceitos, instruções de uso, referências e validação. A extensão Markdown indica um texto formatado com títulos, listas e links. |
| [`index.html`](index.html) | Estrutura e conteúdo do exercício visual. O HTML define os títulos, os trechos, as anotações e os links internos. |
| [`style.css`](style.css) | Aparência da página. O CSS define cores, espaçamento, destaque das anotações e adaptação para telas estreitas. |
| [`CHECKLIST.md`](CHECKLIST.md) | Lista de verificação para situações do dia a dia e ações iniciais após suspeita de comprometimento. |
| [`PUBLICACAO.md`](PUBLICACAO.md) | Passo a passo para publicar manualmente os arquivos na sua conta profissional do GitHub. |

## Créditos e uso de IA

Agradecimentos à **DIO** pela trilha do [Santander Bootcamp Cibersegurança](https://www.dio.me/bootcamp/santander-ciberseguranca-2024) e ao instrutor **Cassiano Peres** pelo conteúdo de cibersegurança que inspirou o estudo.

O Codex foi usado para estruturar o projeto, redigir e revisar a documentação, escrever o HTML e o CSS e auxiliar nas verificações. As fontes externas estão ligadas às afirmações que sustentam. O uso de IA faz parte do processo de elaboração deste projeto de estudo.

## Validação local

Verificações realizadas em 3 de dezembro de 2026.

| Verificação | Resultado |
| --- | --- |
| Arquivos e documentação | Os cinco arquivos abriram em UTF-8. Os links relativos apontaram para arquivos existentes. |
| HTML e CSS | Os dois arquivos passaram pela análise de sintaxe. |
| Demonstração no Microsoft Edge | A página foi revisada visualmente nas larguras de 360 e 1280 px. O link de atalho e os quatro marcadores responderam ao teclado, com foco no destino e destaque nas anotações. |
| Funcionamento offline | Nos dois tamanhos, a página carregou apenas o HTML e o CSS locais, sem erros de console ou requisições externas. A inspeção do DOM confirmou a ausência de formulários, campos de entrada e scripts. |
