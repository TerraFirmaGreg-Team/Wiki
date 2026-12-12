---
title: Atualizando a Versão Java de sua Instância
order: 3
---
<style scoped>
/* center figures */
figure {
  text-align: center;
  margin: 1.5rem auto;
}

/* center figure captions */
figcaption {
  text-align: center;
  font-size: 0.9em;
  color: var(--vp-c-text-2); /* VitePress secondary text color */
  margin-top: 0.5rem;
}

/* center image within figure */
figure img {
  margin: 0 auto;
}
</style>

# Atualizando o Java

:::warning NOTA
Usar o ZGC irá fazer com que o AllTheLeaks envie avisos no chat que seu jogo tem vazamentos de memória. Ele não tem. O ZGC não executa o coletor de lixo tão frequentemente  como o G1, então sua utilização de memória padrão será maior. **Isso não significa que seu desempenho será pior**. Na verdade, será quase definitivamente melhor. Se você não quiser usar o ZGC, não inclua os argumentos do Java incluídos neste guia. O Java 21 ainda terá um desempenho melhor do que o Java 17.
:::

## Prism

:::details TLDR
1. Baixe a última versão do Adoptium Eclipse Temurin JRE 21 através da interface do Launcher Prism **Install Java Wizard** ou baixe-o no [site do Adoptium](https://adoptium.net/temurin/releases?version=21&os=any&arch=any). Defina seu caminho como o executável Java da instância.
2. Habilite "Ignorar Verificações de Compatibilidade Java".
3. Copie esses em seus argumentos Java:
  ```
  -XX:+UseZGC
  -XX:+ZGenerational
  ```
4. Você já pode continuar!
:::

5. Abra a janela **Editar** da sua instância e navegue para a guia **Configurações**.
6. Na aba **Configurações**, clique na subguia **Java**.
7. Na seção "Instalação do Java", clique no botão "Abrir Downloader".

<figure>
  <img src="https://raw.githubusercontent.com/TerraFirmaGreg-Team/.github/2ba9f7033bc7e9c117df6ac008e1d8de2bc7ccdf/wiki/en_us/modpack/the-jvm-and-tfg/instance_java_settings_screen.png" alt="placeholder"><figcaption>Se você já tem uma versão mais recente do Java instalada, você também pode defini-la como seu executável Java aqui.</figcaption>
</figure>

4. No final do Assistente de Instalação Java, desmarque a caixa de seleção "Recomendado". Isso nos permite baixar versões do Java que não são oficialmente suportadas por nossa instalação de Minecraft.

5. Clique em **Adoptium** na coluna à esquerda, depois em **Java 21** na coluna versão principal, então selecione a versão mais recente do **Eclipse Temurin JRE 21**, que estará no topo da coluna mais à direita.

<figure>
  <img src="https://github.com/TerraFirmaGreg-Team/.github/blob/main/wiki/en_us/modpack/the-jvm-and-tfg/install_java_wizard.png?raw=true" alt="placeholder"><figcaption>Você é livre para usar qualquer runtime que você quiser, mas é isso que a equipe do TFG recomenda.</figcaption></figure>

6. Uma vez que o runtime terminar o download, o Prism fechará automaticamente o Assistente de Instalação Java e o retornará à janela Editar da sua instância. Em "Instalação Java", clique no botão "Detectar" abaixo do campo de texto "Executável Java".

<figure>
  <img src="https://github.com/TerraFirmaGreg-Team/.github/blob/main/wiki/en_us/modpack/the-jvm-and-tfg/instance_java_detect.png?raw=true" alt="placeholder"><figcaption>Se você já sabe o caminho para o novo executável Java, também pode colá-lo no campo de texto.</figcaption></figure>

7. Selecione a versão Java que você acabou de baixar. No meu caso, baixei o **Java 21.0.12.8**, portanto selecionarei a Versão **21.0.12**. Clique "OK".

<figure>
  <img src="https://github.com/TerraFirmaGreg-Team/.github/blob/main/wiki/en_us/modpack/the-jvm-and-tfg/select_java_version.png?raw=true" alt="placeholder"><figcaption>Geralmente é melhor escolher a versão mais recente disponível.</figcaption></figure>

8. Marque "Ignorar verificações de compatibilidade com Java" e "Argumentos Java" e cole esses comandos no campo de argumentos:
```
-XX:+UseZGC
-XX:+ZGenerational
```
Por último, clique em "Testar Configurações" para confirmar que tudo está funcionando corretamente. Se você vir uma janela de sucesso de teste, então parabéns! Você atualizou com sucesso a versão Java do seu jogo.

<figure>
  <img src="https://github.com/TerraFirmaGreg-Team/.github/blob/main/wiki/en_us/modpack/the-jvm-and-tfg/skip_checks_args_test.png?raw=true" alt="placeholder"><figcaption>Se a verificação falhar, leia novamente este guia. Você provavelmente cometeu bola em algum lugar.</figcaption>
</figure>

## CurseForge

Se você quiser contribuir com um guia para o CurseForge, entre em contato no Discord! Nós adoraríamos receber sua contribuição!
