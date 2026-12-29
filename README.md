<p align="center">
  <img src="https://raw.githubusercontent.com/AOSPA-FORK/AOSPA-FORK/main/banner-aospa-fork.png" alt="AOSPA-FORK" />
</p>

# AOSPA-FORK

Fork **não oficial** da [Paranoid Android](https://github.com/AOSPA) (AOSPA), baseada no Android 17 (Calcite).

É um projeto pessoal para manter a base da Qualcomm atualizada, aprender mais sobre desenvolvimento Android e, aos poucos, adicionar personalizações próprias. Não tem ligação com a equipe da AOSPA: não reporte a eles problemas encontrados aqui.

## Estado atual

| Item | Situação |
| --- | --- |
| Android | 17 (Calcite) |
| Base da Qualcomm | `LA.QSSI.17.0.r1-13400`, em integração |
| QPR2 | Aguardando a base QSSI da Qualcomm |
| Builds públicas | Ainda não disponíveis |

## Aparelhos

| Aparelho | Codinome | Situação |
| --- | --- | --- |
| Xiaomi 12T Pro | `diting` | Em testes |

## Branches

- `calcite`: igual à da AOSPA, usada como base estável.
- `calcite-13400`: atualização para a `LA.QSSI.17.0.r1-13400`, em testes.

## Baixar o código

```bash
repo init -u https://github.com/AOSPA-FORK/manifest -b calcite
repo sync -c -j8 --no-tags --no-clone-bundle
```

## Contribuir

1. Faça um fork do repositório que você quer alterar.
2. Use uma mensagem de commit clara, por exemplo `SystemUI: Fix clock alignment`.
3. Ao trazer código de outra ROM, use `git cherry-pick -x` e mantenha o autor original.
4. Abra um pull request explicando o que mudou e em qual aparelho você testou.

## Créditos

- [Paranoid Android (AOSPA)](https://github.com/AOSPA), a base deste projeto
- [Project PenguinOS](https://github.com/Project-PenguinOS), referência para a atualização da base QSSI
- [Android Open Source Project](https://source.android.com)
- [CodeLinaro](https://www.codelinaro.org) e Qualcomm

## Aviso

Instalar uma ROM customizada pode apagar seus dados ou deixar o aparelho sem funcionar. Faça backup antes. Você é responsável pelo que instala no seu aparelho.
