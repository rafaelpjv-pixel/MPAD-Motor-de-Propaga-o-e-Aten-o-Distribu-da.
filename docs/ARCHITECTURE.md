# Arquitetura v0.4 — proposta

## Quatro componentes
1. Observação: adaptadores de métricas autorizadas; importação de fixtures sintéticas.
2. Campo: estado experimental compacto, eventos e memória temporal; observações reais agregadas em armazenamento separado.
3. Núcleo matemático: simulação, estatística, avaliação de eficiência comercial e comparação com baselines.
4. Execução: interface futura, desabilitada inicialmente; aprovação humana obrigatória.

```mermaid
flowchart TD
 A[Fixtures sintéticas] --> B[Validação e memória]
 C[Muse: métricas agregadas autorizadas] --> B
 B --> D[Campo experimental separado do observado]
 D --> E[Simulação e avaliação]
 E --> F[Relatório de evidências]
 F --> G[Revisão humana]
```

## Contratos
Eventos incluem origem, instante, unidade, janela temporal, classificação observado/estimado/simulado e versão de esquema. Métricas desconhecidas não são zero. Alcance de contas distintas não deve ser somado como alcance único sem evidência de deduplicação. Recompras devem ser contabilizadas em origem comercial autorizada e agregadas antes da ingestão.

## Representação
Índices implícitos e arrays compactos para universo sintético. Processamento em lote e incremental quando equivalente a recomputação integral. Sem arquivo por pessoa. NumPy/SciPy candidatos; Arrow/Parquet quando necessários. Comparar RAM, tempo, precisão e reprodução. Não pressupor GPU.

## Adaptadores
- Synthetic: primeiro e obrigatório.
- Muse: candidato a piloto somente leitura, métricas agregadas de conta profissional autorizada; validar disponibilidade, exportação e consistência.
- Reportei: candidato alternativo, sem dependência obrigatória.
- TikTok: reservado, desabilitado.
- Gemini: candidato futuro para classificação de vídeos autorizados; não é fonte de métricas TikTok.

## Limites
Sem mapeamento nominal massivo, rastreamento entre plataformas, perfil psicológico individual, promoção política ou pessoal. Nenhum tráfego pago real nesta fase. Participação voluntária, transparência e aprovação de orçamento antes de qualquer piloto.

## Marcos
M00 contratos e testes; M01 campo sintético; M02 memória; M03 dinâmica experimental; M04 benchmarks; M05 comparação de eficiência comercial; M06 observatório agregado; M07 validação de adaptadores; M08 piloto supervisionado condicionado à revisão.

Documentação somente: decisões propostas, implementação pendente.
