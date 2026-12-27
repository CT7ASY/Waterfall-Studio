# Waterfall Studio

**Texto e imagens no waterfall de rádio.**

Software gratuito para Windows, desenvolvido por **Eduardo Arraia — CT7ASY**, com assistência do OpenAI Codex na programação, revisão de código, testes e documentação, sob orientação e validação do autor.

[**Descarregar o instalador para Windows**](https://github.com/CT7ASY/Waterfall-Studio/releases/latest)

## Consola do programa

![Consola do Waterfall Studio](waterfall-studio-console.png)

## Exemplos de receção

Capturas de waterfall fornecidas pelo autor. As três imagens têm as mesmas dimensões, mantendo a proporção e o conteúdo completo.

| Satélite | Golfinho | Sereia |
|:---:|:---:|:---:|
| <img src="waterfall-satelite.png" alt="Satélite no waterfall" width="220" height="209"> | <img src="waterfall-golfinho.png" alt="Golfinho no waterfall" width="220" height="209"> | <img src="waterfall-sereia.png" alt="Sereia no waterfall" width="220" height="209"> |

## Funcionalidades

- Conversão de texto e imagens em áudio para visualização no waterfall de um recetor de rádio.
- Texto e imagem em duas pré-visualizações, com troca de posição.
- Ativação independente do texto e da imagem, conservando o conteúdo quando desligados.
- Negativo da imagem e tamanho da letra ajustável.
- Largura ajustável até 10000 Hz, com início fixo em 100 Hz e número de tons calculado automaticamente.
- Varrimento ajustável e modos USB/LSB.
- Exportação de áudio WAV a 48000 Hz.
- Escolha da saída de áudio e volume nas definições.
- Hamlib incluído para controlo do PTT por porta COM ou IP, com escolha do modelo do rádio.
- Memória das configurações, incluindo indicativo, saída de áudio, volume, largura e tamanho do texto.
- Janela compacta, sem barra de título do Windows, com botões próprios para minimizar e fechar.

O resultado no recetor depende também da largura, da velocidade e da resolução FFT do waterfall utilizado.

## Instalação

1. Abre [Releases](https://github.com/CT7ASY/Waterfall-Studio/releases/latest).
2. Descarrega **WaterfallStudio-Setup-1.0.1.exe**, a versão mais recente.
3. Fecha qualquer versão aberta do Waterfall Studio e executa o instalador.
4. O programa fica em **`C:\CT7ASY\Waterfall Studio`**, com o atalho **Waterfall Studio** no Ambiente de Trabalho.
5. Na Configuração, escolhe a saída de áudio e, se pretenderes controlo de PTT, o modelo e a ligação ao rádio.

O executável **CT7ASY-Waterfall.exe** fica dentro da pasta **Waterfall Studio**, com as pastas `assets`, `hamlib` e `Samples`.

### Imagens de exemplo

A pasta **Samples** acompanha o instalador e contém **Sereia 3.jpg**, **Golfinho.jpg** e **Satelite 2.jpg**. O botão **Carregar imagem** abre primeiro esta pasta, junto do executável. As imagens originais também estão disponíveis em [Samples](Samples).

Requer **Windows 10/11 de 64 bits** com **Microsoft .NET Framework 4.8**. O Hamlib é instalado com o programa; não é necessário configurar o rigctld separadamente.

Os valores numéricos são confirmados com **Enter**. O arranque e a atualização das pré-visualizações não iniciam áudio nem PTT.

## Atualizações

O programa verifica novas versões estáveis deste repositório ao abrir. Também podes usar **Configuração → Sobre → Procurar atualizações**.

Quando existe uma nova versão, podes descarregar o instalador dentro da aplicação. O tamanho e o SHA-256 são verificados antes de permitir a execução. A instalação pede confirmação e só avança com o programa sem emissão, preservando as definições guardadas.

Uma falha de Internet não impede a utilização do programa. O indicativo e estatísticas de utilização não são enviados.

## Definições e desinstalação

As definições ficam em `%LOCALAPPDATA%\CT7ASY\WaterfallStudio\settings.xml`. Não são incluídas nesta publicação e são conservadas nas atualizações e na desinstalação.

Para remover o programa, usa **Waterfall Studio** em **Aplicações instaladas** do Windows, ou `C:\CT7ASY\Waterfall Studio\Uninstall.exe`.

## Direitos e componentes de terceiros

© 2026 Eduardo Arraia — CT7ASY. Todos os direitos reservados. A utilização é gratuita, mas não implica a cedência dos direitos de autor. Consulta [LICENSE.txt](LICENSE.txt).

Esta publicação disponibiliza o instalador, instruções e imagens. O código-fonte do Waterfall Studio mantém-se privado.

O pacote inclui **Hamlib 4.7.2**, libusb, libgcc e libwinpthread, com as respetivas licenças, autores e fonte correspondente em `hamlib`. Essas licenças mantêm-se independentes das condições do Waterfall Studio.

O programa e o instalador ainda não têm assinatura digital. O ficheiro **SHA256SUMS.txt** da Release permite conferir o instalador descarregado.
