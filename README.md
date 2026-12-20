# OralMedBench — scoring code

Code for *"Benchmarking large language models for dental knowledge assessment in oral
health education: a bilingual OralMedQA study"*.

Aligns archived model responses to frozen items, parses answers, and computes
fixed-denominator accuracy, option-label macro metrics, Wilson intervals, and exact
McNemar tests with Holm adjustment.

## Note

This is a cleaned, anonymized re-implementation, not the original execution snapshot.
**No data are included**: benchmark items and model responses are third-party material,
available from the corresponding author on reasonable request.

## Files

| File | Purpose |
| --- | --- |
| `align.py` | Align archived responses to frozen items |
| `build_scoring_matrix.py` | Build the complete model × item scoring matrix |
| `parser.py` | Extract the predicted label(s) from a raw response |
| `score_aligned.py` | Accuracy, Macro-P/R/F1, Wilson CI |
| `paired_stats.py` | Exact McNemar + Holm |
| `scoring_input.py` | Input validation |
| `Prompt_Construction/` | Historical prompt templates and provenance |
| `examples/`, `tests/` | Synthetic run and smoke tests |

## Run

Python 3.10+. Scoring scripts use only the standard library.

## Not included

- Benchmark items, responses, and membership tables (third-party material).
- Historical notebooks (contain credentials and copyrighted item text).
- Resampling code for the Macro-F1 bootstrap, permutation tests, and Spearman
  estimates.

## License

MIT. No third-party question text is distributed.

## Citation

```bibtex
@article{oralmedqa2026,
  title   = {Benchmarking large language models for dental knowledge assessment in
             oral health education: a bilingual OralMedQA study},
  author  = {Che, Yun-Ting and Huang, Ze-Yu and Zhou, Cheng-Ke Zhang, Lan-Yi
             Li, Le-Jia Su, Xuan-Yu Li, Meng-Yao Yin, Shu-Jin and Li, Hao},
  journal = {BMC Oral Health},
  year    = {2026}
}
```

Contact: Hao Li — lihaowhusos@whu.edu.cn
