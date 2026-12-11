<p align="center">
  <a href="https://mirpaypagamentos.com.br">
    <img src="assets/banner.png" alt="Mirpay: checkout PIX embutido no seu site" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://mirpaypagamentos.com.br"><b>Site</b></a> ·
  <a href="https://mirpaypagamentos.com.br/criar-conta"><b>Criar conta</b></a> ·
  <a href="https://mirpaypagamentos.com.br/llms.txt"><b>Docs para IA (llms.txt)</b></a>
</p>

O Mirpay é um checkout PIX embutido. O cliente paga no seu site, sem redirecionamento, e você recebe a confirmação em segundos.

- **No seu site.** O QR code aparece na sua página, com um script e um `<div>`.
- **Confirmação automática.** Webhook `transaction.paid` assinado ou consulta à API do lado do servidor.
- **Hub do lojista.** Cobranças, links de pagamento, histórico, pixel de conversão e saque por PIX.

```html
<script src="https://mirpaypagamentos.com.br/v14/tag.js" async></script>
<div data-mirpay-pix
  data-account="seu_id_de_conta"
  data-product-id="id_do_produto"
  data-redirect="https://seusite.com/obrigado"></div>
```

<sub>Feito no Brasil 🇧🇷 · Go · Vue · Postgres</sub>
