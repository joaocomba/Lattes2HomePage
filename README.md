# Página acadêmica a partir do currículo Lattes

O navegador lê o currículo em `cv.xml` e as opções da página em **`site-config.js`**. Basta editar esses arquivos e recarregar a página. O site é estático e dispensa Node.js, instalação de pacotes e compilação.

## Duas formas de visualizar e testar a página

Você pode conferir o resultado de uma destas formas:

1. **Na hospedagem:** envie os arquivos para o seu site e abra o endereço da página no navegador. Esta é a opção mais direta para quem já possui uma hospedagem.
2. **No computador:** execute um servidor HTTP local na pasta do projeto e abra a página pelo endereço indicado. Não abra `index.html` apenas com um duplo clique, pois o navegador pode impedir a leitura de `cv.xml`.

As instruções completas para o teste local estão na seção [Como testar no computador](#como-testar-no-computador). Os arquivos necessários para a hospedagem estão na seção [Publicação](#publicação).

## Primeiros passos

1. Baixe o projeto e extraia os arquivos em uma pasta.
2. Exporte seu currículo Lattes em XML. Se receber um ZIP, extraia o arquivo XML.
3. Renomeie o XML para `cv.xml` e coloque-o na mesma pasta de `index.html`.
4. Abra `site-config.js` em um editor de texto e substitua os exemplos pelos seus dados. Salve em UTF-8.
5. Se quiser usar uma foto, copie a imagem para a mesma pasta e informe o nome exato em `photo`.

## Como testar no computador

O navegador precisa de um servidor HTTP para carregar o currículo automaticamente. Abrir `index.html` com um duplo clique pode impedir a leitura do XML.

Se tiver Python 3, abra o terminal na pasta de `index.html` e execute o comando do seu sistema.

**macOS e Linux**

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

**Windows (PowerShell)**

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

Mantenha o terminal aberto e acesse [http://127.0.0.1:8765/](http://127.0.0.1:8765/). Confira o nome, a biografia e as publicações. Para encerrar o servidor, pressione Ctrl+C.

Sem Python, você pode usar outro servidor estático, como a extensão Live Server do VS Code, ou testar diretamente na hospedagem.

## Como editar `site-config.js`

Mantenha a primeira linha com `window.SITE_CONFIG = {` e o fechamento `};`. Use aspas em torno dos textos e vírgulas entre os campos. Este exemplo inclui links opcionais para páginas próprias.

```js
window.SITE_CONFIG = {
  "publicServantLabel": "Public Servant",
  "eyebrow": "Research Area 1 | Research Area 2 | Research Area 3",
  "title": "Full Professor",
  "institution": "Instituto de Informatica, UFRGS",
  "institutionUrl": "https://www.inf.ufrgs.br",
  "description": "Escreva uma mini-bio. Se deixar em branco, será usado o \"Resumo\" do Lattes",
  "photo": "foto.jpeg",
  "photoAlt": "Retrato da professora",
  "customIcons": {},
  "links": {
    "scholar": "",
    "orcid": "",
    "dblp": "",
    "github": "",
    "linkedin": ""
  },
  "curatedPages": {
    "publications": {
      "text": "Consulte também a",
      "label": "lista comentada de publicações",
      "url": "https://example.org/publicacoes"
    },
    "students": "https://example.org/orientacoes"
  }
};
```

- O campo opcional `publicServantLabel` define como exibir todos os vínculos “Servidor público” nas atividades profissionais. Por exemplo, use `"Full Professor"` se esse título se aplicar a todos esses vínculos. Sem o campo ou com o valor vazio, o site usa `"Public Servant"`. O título no topo da página continua definido por `title`.
- Use `title` para o cargo e `institution` para a instituição. Deixe `institutionUrl` vazio ou remova-o para exibir a instituição sem link.
- O texto de `description` substitui o resumo do currículo. Deixe esse campo vazio ou remova-o para usar o resumo do XML.
- Deixe `photo` ou um endereço em `links` com o valor `""` para ocultá-lo. Em `photoAlt`, descreva a imagem para leitores de tela.
- Em `curatedPages`, use uma URL ou um objeto com `text`, `label` e `url`. As seções disponíveis são `publications`, `students`, `projects` e `teaching`. Omita as que não usa.
- Se estiver migrando de uma versão anterior, guarde uma cópia das suas configurações antes de substituir os arquivos do site.

## Ícones personalizados

Para incluir um link com outro ícone, basta configurar `site-config.js` e enviar a imagem. Não é preciso editar `main.js`.

Adicione o endereço ao objeto `links` e o caminho da imagem ao objeto `customIcons`. Use exatamente a mesma chave, inclusive maiúsculas e espaços. Preserve as outras entradas. Por exemplo:

```javascript
"links": {
  "ResearchGate": "https://www.researchgate.net/profile/Seu-Perfil",
  "Meu laboratório": "https://example.org/"
},
"customIcons": {
  "ResearchGate": "icons/researchgate.svg",
  "Meu laboratório": "icons/laboratorio.png"
}
```

Os caminhos são relativos a `index.html`. Envie também os arquivos de imagem ao servidor. Prefira imagens quadradas, exibidas em 19 × 19 pixels.

- Para trocar um ícone padrão, use a chave correspondente em `customIcons` (`lattes`, `scholar`, `orcid`, `dblp`, `github` ou `linkedin`).
- Para restaurar os padrões, deixe `"customIcons": {}` ou remova o campo.
- Se não houver ícone cadastrado ou a imagem escolhida não carregar, o link continua funcionando com a seta ↗.

## Dados do currículo

Conforme os dados disponíveis, a página lê nome, instituição, endereço profissional, e-mail principal, link do Lattes, formação, publicações, atividades profissionais, projetos, orientações e ensino. Para atualizar o currículo, substitua `cv.xml`.

A seção de contato exibe apenas o primeiro e-mail profissional. Na ausência desse campo, usa o endereço institucional marcado com `I:` em `ELETRONICO` ou o primeiro e-mail de uma lista sem marcadores. Se houver apenas um endereço residencial marcado com `R:`, a seção omite o e-mail.

## Publicação

**O XML completo ficará acessível ao público**, inclusive campos que a página não exibe. Revise o arquivo antes de enviá-lo e remova dados que não deseja divulgar.

Envie para a mesma pasta da hospedagem estática os arquivos abaixo e a foto, se usada.

- `index.html`
- `styles.css`
- `main.js`
- `site-config.js`
- `cv.xml`
- `inf-logo-2.0.jpeg`
- `favicon.ico`
- Pasta `icons/` com os seis ícones dos perfis. Envie a pasta junto com `index.html`. Se um perfil não tiver logotipo cadastrado ou o arquivo não carregar, o site mostra ↗.

Não envie cópias de segurança. Se o conteúdo não aparecer, confira os nomes dos arquivos, inclusive maiúsculas e minúsculas, e recarregue com Cmd+Shift+R no Mac ou Ctrl+Shift+R no Windows e Linux.
