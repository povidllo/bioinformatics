# Сравнение моделей ESMFold и AlphaFold2
Для [последовательности из 100 аминокислот](sequence.fasta) я построил две модели в Google Colab. Первую получил в [ESMFold](notebooks/ESMFold.ipynb), вторую в [AlphaFold2](notebooks/AlphaFold2.ipynb). Для сравнения взял [модель ESMFold](ESMFold.pdb) и [модель AlphaFold2 с первым рангом](AlphaFold2_d4e35_unrelaxed_rank_001_alphafold2_ptm_model_1_seed_000.pdb). В обоих PDB цепь A содержит все 100 остатков.

## Результат выравнивания

В RCSB PDB Pairwise Structure Alignment я выбрал метод jFATCAT-flexible и цепь A в обоих файлах. Опорной структурой была ESMFold. Программа совместила 89 из 100 остатков в двух блоках. Общий RMSD по атомам Cα после гибкого совмещения составил 1,32 A. [Настройки](images/settings.png) и [таблица результатов RCSB](images/result.png).

Лучше всего модели совпали на участке с 29-го по 100-й остаток (72 аминокислоты). На участке с 10-го по 26-й остаток расхождения заметнее. Первые девять остатков, а также позиции 27 и 28 в структурное выравнивание не вошли. Оба метода предсказали близкую форму большей части белка. Значение RMSD относится к двум отдельно совмещенным блокам.

![Совмещение цепей A в PyMOL. ESMFold показана оранжевым, AlphaFold2 синим.](images/alignment.png)

В PyMOL модель ESMFold показана оранжевым, AlphaFold2 синим. [Сессия PyMOL](alignment.pse).

Из RCSB сохранены [ответ сервера](rcsb_result.txt), [совмещенные координаты](structures_2026-12-6-14-14-51.zip), [выравнивание последовательностей](sequence_alignment_2026-12-6-14-14-51.fasta) и [матрицы преобразований](transformation_matrices_2026-12-6-14-14-51.json).
