# Relatório de auditoria e correções — Mix Aura Vocal Premium 2027

Data: 15/12/2026

## Correções aplicadas

### CLEAN / Noise Gate
- Corrigida a direção da suavização do ganho. Antes, o Gate fechava rapidamente e abria lentamente, o que podia atenuar o início de consoantes e palavras.
- Agora a abertura usa recuperação rápida (2 ms) e o fechamento usa recuperação lenta (240 ms).
- O detector usa ataque de 1,5 ms, release de 180 ms e hold de 100 ms.
- Mantidos os limiares de -54/-60 dBFS e a redução máxima suave de 15 dB; o Gate continua sendo expansor, não mute.
- Foram adicionados testes para início de palavra, dicção baixa, cauda de frase e redução gradual de pausas em 44,1, 48 e 96 kHz.

### Supressor dinâmico de ressonâncias
- O supressor de quatro bandas já existia e estava integrado ao processamento; não foi substituído por EQ fixa.
- Corrigido o reset: agora ele também zera os coeficientes dos cortes dinâmicos, além de limpar os detectores e estados.
- Foram adicionados testes de redução de ressonância, preservação de corpo em 220 Hz e retorno ao estado neutro após reset, em 44,1, 48 e 96 kHz.

### Licença e múltiplas instâncias
- Mantidas as correções de persistência da ativação compartilhada no computador e o bloqueio de sobrescrita por snapshots antigos de projetos.
- Mantidos os dados da licença fora do estado serializado de novos projetos; a migração de projetos antigos continua disponível apenas quando não há ativação local.
- Corrigido o cabeçalho HTTP `Content-Type` para enviar CRLF real, em vez de barras invertidas literais.
- Não foram alterados o endpoint, o contrato da API, as credenciais, o painel administrativo nem as regras de licença.

### Presets
- A auditoria encontrou os três nomes solicitados já presentes: `MC Jacaré`, `MC Lele JP` e `MC Negão Original`.
- Os três já estavam registrados uma única vez e tinham parâmetros diferentes; foram preservados, sem duplicação.
- Total confirmado: 48 presets — 21 TRAP, 23 FUNK e 4 REFERÊNCIA.
- `JAPA NK` já existia no conjunto anterior e foi preservado; não foi criado outro preset a partir dos créditos da faixa.
- Ampliado o teste para exigir unicidade e diferenças reais de parâmetros entre os três presets solicitados.

## Verificações executadas

1. `DspCleanTests.cpp`: compilado e executado com GCC. PASS em 44,1, 48 e 96 kHz para abertura rápida do Gate, preservação de sinais baixos, hold/cauda, atenuação de pausas, supressão dinâmica, preservação de corpo e reset.
2. `check_preset_reverb.cpp`: compilado e executado com GCC. PASS: 48 presets; 21 TRAP, 23 FUNK, 4 REFERÊNCIA; delay máximo de fábrica 18%; reverb máximo de fábrica 16%; nomes únicos e os três presets solicitados distintos.
3. Gravação `voz funk.wav`: analisada e processada diretamente pelos módulos C++ de Gate e supressor dinâmico (não pela cadeia JUCE completa). Arquivo estéreo, 44,1 kHz, 221,508 s; pico original 0,9999695 (-0,00027 dBFS); RMS original -21,955 dBFS. Após esses dois módulos, RMS -21,956 dBFS e pico 0,999967. O resultado global praticamente igual é compatível com uma gravação dominada pela voz, enquanto as pausas são atenuadas; não é uma comparação auditiva da cadeia completa.
4. Integridade do pacote ZIP: verificada sem erros.

## Itens preservados
- Interface e arquivos do editor.
- IDs dos parâmetros, IDs do plugin e Product ID.
- Presets existentes e recursos do projeto.
- API de licença e painel administrativo.
- Estrutura completa do código-fonte, incluindo apps, documentação, testes e recursos.

## Limitações pendentes
- O ambiente atual não contém JUCE 7.0.12 nem uma cópia local do framework. Por isso, não foi possível compilar o plugin VST3 nem executar `ProcessorTests.cpp`, que depende do JUCE.
- Não foi possível testar no Windows/FL Studio a persistência da licença em várias instâncias nem ouvir a cadeia completa do plugin dentro do host.
- Compressor, delay, reverb, de-esser, limiter e saída foram revisados no código e nos testes existentes; não foram retunados sem a possibilidade de executar a cadeia completa, para evitar regressões nos presets.
- As referências dos três artistas são aproximações técnicas a partir dos parâmetros já existentes. Não foi feita afirmação de correspondência sonora exata sem as gravações de referência isoladas.

**Status:** correções de código e testes DSP independentes concluídos. Compilação VST3 e validação final no FL Studio continuam pendentes.
