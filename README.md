# AliMovie

Editor de vídeo para Mac: timeline, cor, efeitos, legendas, mixer e exportação acelerada pela GPU (WebGPU + Media Engine da Apple).

Este repositório contém apenas o **instalador**. O código-fonte é privado.

## Baixar

Vá em **[Releases](../../releases/latest)** e baixe o arquivo `AliMovie-x.y.z.dmg`.

- Mac com chip Apple (M1, M2, M3…) ou Intel
- macOS 13 Ventura ou mais novo

## Instalar

1. Abra o `.dmg` e arraste o **AliMovie** para a pasta **Aplicativos**.
2. Na primeira vez, o macOS avisa que o app é de um "desenvolvedor não identificado" (o app ainda não tem a assinatura paga da Apple). Para abrir:
   - clique com o **botão direito** no AliMovie em Aplicativos → **Abrir** → **Abrir**;
   - ou em **Ajustes do Sistema → Privacidade e Segurança**, clique em **Abrir Mesmo Assim**.
3. Das próximas vezes ele abre normalmente.

## Verificar o download (opcional)

O SHA-256 de cada instalador está na página do release. No Terminal:

```bash
shasum -a 256 ~/Downloads/AliMovie-0.1.0.dmg
```
