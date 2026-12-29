# Guia de instalação

## Antes de começar

Você precisa de:

- A sua própria ISO americana original de Metal Saga, código SLUS-21293.
- Windows de 64 bits. O aplicador foi conferido no Windows 11.
- 2 GB livres na pasta onde está a ISO.
- O emulador [PCSX2](https://pcsx2.net/) configurado. Ele exige a BIOS do seu PlayStation 2.

O download não inclui o jogo, a BIOS nem o emulador.

## Confira a ISO

| | |
| --- | --- |
| Tamanho | 1.704.427.520 bytes |
| CRC32 | `34965413` |
| SHA-256 | `ef8405bf9e34bffd7846bcf3386a73464864823e20cd46ee9dacec514028b403` |

No 7-Zip, clique com o botão direito no arquivo e escolha **CRC SHA > CRC-32**. O nome do arquivo não importa: o aplicador confere o conteúdo.

## Aplicar no Windows

1. Baixe [`MetalSaga-PTBR-v071-Patch.zip`](https://github.com/KernellTozi/MetalSagaTraducao/releases/latest) e extraia **todos** os arquivos para uma pasta.
2. Abra `Aplicar-Patch.cmd` e escolha a ISO original. Você também pode arrastar a ISO para cima dele.
3. Aguarde a conferência. A ISO em português, `MetalSaga-PTBR-v071.iso`, aparece na mesma pasta da original.
4. Abra a ISO nova no PCSX2.

A ISO original não é alterada, e nenhum arquivo existente é sobrescrito.

## Aplicar em outros sistemas

O ZIP traz o arquivo `MetalSaga-PTBR-v071.xdelta`. Com o [xdelta3](https://github.com/jmacd/xdelta) instalado:

```
xdelta3 -d -s "Original.iso" "MetalSaga-PTBR-v071.xdelta" "MetalSaga-PTBR-v071.iso"
```

O resultado certo tem 1.704.427.520 bytes, CRC32 `45168F96` e SHA-256 `3365db67d5feebd4795a1b5b706724c84d0982da30b5b6fd6993b6f3b52e11cf`.

## Atualizar de uma versão anterior

Aplique o patch novo na ISO **americana original**, e não na que já está traduzida. Antes de trocar, salve dentro do jogo, no memory card, e continue por esse save. Evite os save states do emulador feitos na versão anterior: eles guardam a memória do jogo antigo, com os textos dele.

## Se algo não funcionar

- **O aplicador recusa a ISO:** ela não é a americana original. Confira o tamanho e o CRC32. CHD, ISO modificada ou já traduzida não servem.
- **Ele diz que o arquivo já existe:** mova ou renomeie a `MetalSaga-PTBR-v071.iso` antiga e tente de novo.
- **Falta um arquivo:** extraia o ZIP inteiro antes de abrir o `Aplicar-Patch.cmd`.

Ainda com problema? [Abra uma issue](https://github.com/KernellTozi/MetalSagaTraducao/issues/new/choose).
