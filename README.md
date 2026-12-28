# Воспроизводимые исследования в биологии
## Репозиторый по "Реакция Eulimnogammarus verrucosus" из статьи Jakob, L., Vereshchagina, K.P., Tillmann, A. et al. Thermal reaction norms of key metabolic enzymes reflect divergent physiological and behavioral adaptations of closely related amphipod species. Sci Rep 11, 4562 (2021). https://doi.org/10.1038/s41598-021-83748-2
### Выполнил: Суслов Павел магистратура 1 курс 

В этом репозитории будет находиться анализ анализ статьи _https://doi.org/10.1038/s41598-021-83748-2_ «Реакция байкальских (и прибайкальских) амфипод на постепенное повышение температуры (LT1024 / B24h)», а конкретно реакцию _Eulimnogammarus verrucosus_

Для этого мы запускаем удаленный сервер используя программу **PuTTy**

Чтобы подключиться к удаленному серверу надо правильно настроить параметры для корректного подключения. В Hostname набираем **bioinformatics.isu.ru**, а в порту пишем 627, выбираем тип подключения SSH.
Данные для подключения можно сохранить, чтобы не вводить их еще раз, для Saved Sessions вводим любое имя и нажимаем кнопку «save», при следующем использовании приложения можно будет просто выбрать сохранение имя и нажать «load».

<img width="454" height="442" alt="1" src="https://github.com/user-attachments/assets/178c7e1e-5142-461b-8451-d671aaa05cbd" />

После того как мы подключились к серверу мы должны придумать логин и пароль (пароль не отображается визуально в целях безопасности). Login: 2026_RR_St3

Далее мы скачиваем данные используя команду:
```
nano accessions.txt
```
<img width="974" height="32" alt="image" src="https://github.com/user-attachments/assets/5dce24d0-5644-42bd-a841-1f5f70d6ec28" />
Вводим данные:
SRR8205837
SRR8205838
SRR8205919
SRR8205920
SRR8205928
SRR8206022
SRR8206023

<img width="974" height="515" alt="image" src="https://github.com/user-attachments/assets/bcfa8054-6e77-49ac-a363-3bb44c09cf6b" />

Дальше ввести это команду и нажать enter: 
```
for acc in $(cat accessions.txt); do fasterq-dump -A --threads 2 --progress "$acc"; done
```
Пока что на этом этапе оставляем загрузку данных на сервере, и переходим в другую программу **Rstudio** предварительно установив **R** и **Rstudio**

### Данные из выбранной статьи надо проверить их качество, это можно сделать с помощью следующего скрипта:
```
library(openxlsx)
setwd("") #Сюда надо написать путь папки в которой вы работаете
test_table <- read.xlsx("Test_table.xlsx")
hist(test_table$`CS.activity/COX.activity`)
mean(test_table$`CS.activity/COX.activity`)
median(test_table$`CS.activity/COX.activity`)
mean(test_table$`GDH.activity/CS.activity`)
median(test_table$`GDH.activity/CS.activity`)
mean(test_table$`HADH.activity/CS.activity`, na.rm=TRUE)
median(test_table$`HADH.activity/CS.activity`, na.rm=TRUE)
mean(test_table$`LDH.activity/CS.activity`, na.rm=TRUE)
median(test_table$`LDH.activity/CS.activity`, na.rm=TRUE)
mean(test_table$`PK.activity/CS.activity`, na.rm=TRUE)
median(test_table$`PK.activity/CS.activity`, na.rm=TRUE)
mean(test_table$`HADH.activity/PK.activity`, na.rm=TRUE)
median(test_table$`HADH.activity/PK.activity`, na.rm=TRUE)
mean(test_table$`HADH.activity/LDH.activity`, na.rm=TRUE)
median(test_table$`HADH.activity/LDH.activity`, na.rm=TRUE)

shapiro.test(test_table$`CS.activity/COX.activity`)
wilcox.test(test_table$`CS.activity/COX.activity`)
```
(Скрипт можно оптимизировать, сократив повторение)
<img width="974" height="600" alt="image" src="https://github.com/user-attachments/assets/a773166b-b594-4ac2-a2c9-60763b316e82" />
<img width="974" height="268" alt="image" src="https://github.com/user-attachments/assets/6ba57dcc-c6f6-4f61-bb11-d21ab475a276" />
<img width="870" height="316" alt="image" src="https://github.com/user-attachments/assets/d025e642-f443-417a-94e5-56988dbdb09f" />
<img width="974" height="147" alt="image" src="https://github.com/user-attachments/assets/24302fb0-7612-4726-a146-cb034b9b1b36" />
<img width="828" height="228" alt="image" src="https://github.com/user-attachments/assets/0ebc216c-7f17-43ce-af5f-63e1d0ce6f96" />

### Построение графиков в R

Так же можно скачать дополнительные материалы к статье и попробывать воспроизвести часть рисунков. 

Для построения графиков в **R** можно использовать такой скрипт:

```
library(openxlsx)
library(ggplot2)
library(ggpubr)

setwd()

Jakob <- read.xlsx("Test_table.xlsx")

ggplot(Jakob,
       aes(x=factor(`Incubation.temperature.(°C)`), y=`GDH.activity/CS.activity`)) +
  geom_boxplot() + #рисуем боксплот
  geom_pwc(method="wilcox_test", label = "{p.adj}, {p.adj.signif}",
           p.adjust.method = "holm", ref.group = 1) #добавляем статистику

Jakob <- read.xlsx("Test_table.xlsx")
y_col <- "CS.activity/COX.activity"

if (!y_col %in% names(Jakob)) {
  y_alt <- gsub("/", ".", y_col, fixed = TRUE)
  if (y_alt %in% names(Jakob)) {
    message("Столбец найден как: ", y_alt)
    y_col <- y_alt
  } else {
    stop("Столбец '", y_col, "' не найден. Доступные столбцы:\n",
         paste(names(Jakob), collapse = ", "))
  }
}

# 2. Фактор температуры
Jakob$Temp <- factor(Jakob$`Incubation.temperature.(°C)`)

# 3. График
p <- ggplot(Jakob,
            aes(x = Temp,
                y = .data[[y_col]],
                fill = Temp,
                color = Temp)) +
  geom_boxplot(width = 0.6,
               alpha = 0.75,
               outlier.shape = NA,
               color = "#333333",
               linewidth = 0.5) +
  geom_jitter(width = 0.12,
              alpha = 0.65,
              size = 2.2,
              show.legend = FALSE) +
  stat_summary(fun = mean,
               geom = "point",
               shape = 23,
               size = 3,
               fill = "white",
               color = "black",
               show.legend = FALSE) +
  geom_pwc(method = "wilcox_test",
           label = "{p.adj}, {p.adj.signif}",
           p.adjust.method = "holm",
           ref.group = 1) +
  scale_fill_brewer(palette = "Set2") +
  scale_color_brewer(palette = "Set2") +
  labs(title = paste0("Распределение показателя: ", y_col),
       subtitle = "Точки — отдельные наблюдения; ромб — среднее",
       x = "Температура инкубации, °C",
       y = y_col) +
  theme_bw(base_size = 14) +
  theme(
    panel.grid.major.x = element_blank(),
    panel.grid.minor = element_blank(),
    legend.position = "none",
    plot.title = element_text(face = "bold", hjust = 0.5),
    plot.subtitle = element_text(hjust = 0.5),
    axis.title = element_text(face = "bold"),
    axis.text = element_text(color = "black")
  )

print(p)
```
В результате работы данного скрипта мы получим такие красивые графики:
<img width="974" height="617" alt="image" src="https://github.com/user-attachments/assets/3416279e-4d80-4bdb-9794-ca0dba44085c" />
<img width="974" height="608" alt="image" src="https://github.com/user-attachments/assets/108e815a-5729-4f44-87ac-969ed23b11a0" />

### Выравнивание чтений на референс: рачки, Eve.

К этому времени скорее всего уже необходимые данные загрузились на удаленный сервер, поэтому можно приступить к выравниванию данной последовательности 
```
# download reference / скачиваем референс
wget https://ftp.ncbi.nlm.nih.gov/geo/series/GSE129nnn/GSE129069/suppl/GSE129069_EveBCdTP1_ani.fasta.gz
gunzip GSE129069_EveBCdTP1_ani.fasta.gz
# export path to program / прописываем путь к программе
export PATH=$PATH:/media/secondary/apps/trinityrnaseq-v2.14.0/util/
## prepare reference for salmon
align_and_estimate_abundance.pl --transcripts GSE129069_EveBCdTP1_ani.fasta --est_method salmon
--trinity_mode --prep_reference
# download samples file / скачиваем таблицу образцов
wget https://raw.githubusercontent.com/drozdovapb/Reproducible_research/refs/heads/main/Data/Eve_samples.txt
## map with salmon / выравнивание с помощью salmon
align_and_estimate_abundance.pl --transcripts GSE129069_EveBCdTP1_ani.fasta --seqType fq
--samples_file Eve_samples.txt --est_method salmon --trinity_mode --output_dir . --thread_count 2
--SS_lib_type FR
```
### Анализ дифференциальной экспрессии в R

Есть способ облегчить работу с программой **PuTTY**, для этого потребуется скачать программу **Filezilla**

В данной программе так же можно подключить к удаленному серверу используя те же настройки
<img width="1052" height="474" alt="image" src="https://github.com/user-attachments/assets/45e95575-0361-4c8c-8032-5fdf790f9948" />

Подключившись мы можем смотреть содержимое сервера и скачивать нужные файлы, так мы скачиваем файл под названием *"Eve.isoforms.counts.matrix"*, полученный в ходе выполнения выравнивания чтения.
Этот файл мы сохраняем в рабочую папку, и дальше мы вновь запускаем программу **Rstudio**, в ней мы воспользовались данным скриптом:
```
install.packages("BiocManager")
BiocManager::install("EnhancedVolcano")
BiocManager::install("DESeq2")


count_table <- read.table("Eve.isoform.counts.matrix")
count_table <- round(count_table)
sample_table <- data.frame(conditions=c("SRR8205919", "SRR8205920", "SRR8205928",
                                        "SRR8205837", "SRR8205838", "SRR8206022", "SRR8206023"))

library(DESeq2)
ddsFullCountTable <- DESeqDataSetFromMatrix(
  countData = count_table, colData = sample_table, design = ~ conditions)
dds <- DESeq(ddsFullCountTable)
res <- results(dds)

library(EnhancedVolcano)
EnhancedVolcano(res, lab = rownames(res),
                x = 'log2FoldChange', y = 'pvalue',
                pCutoff=0.05, pCutoffCol = 'padj', FCcutoff = 1,
                title="Large Title", subtitle="Subtitle",
                col = c("grey30", "grey30", "grey30", "red2"),
                xlab="", ylab = bquote(~-Log[10] ~ italic(p)),
                caption="", selectLab = "", legendPosition = 'none')

DEGs <- res[abs(res$log2FoldChange) > 2 & res$padj < 0.05 & complete.cases(res$padj), ]
DEGs <- DEGs[order(DEGs$log2FoldChange), ]
DEGs$Transcript <- row.names(DEGs)

library(openxlsx)
```
