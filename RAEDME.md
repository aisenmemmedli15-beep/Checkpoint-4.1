Layihə haqqında Ümumi Məlumat
Bu layihə, süni intellekt sistemlərinin (RAG mühərrikləri və LLM Agentləri) real istifadəyə (production) buraxılmazdan əvvəl onların dəqiqliyini, etibarlılığını və resurs xərclərini avtomatlaşdırılmış şəkildə ölçən **LLM Evaluation Framework** sistemidir.
Sistem real vaxt rejimində test suallarını icra edir, çıxışları **LLM-as-a-Judge (Hakim LLM)** və **Exact Match** metodologiyaları ilə qiymətləndirir, keyfiyyət metriklərini çıxarır və sistemdəki zəiflikləri aşkar etmək üçün **Kök-Səbəb Analizi (Root Cause Analysis)** aparmağa imkan yaradır.
📌 Məzmun
- [Layihənin Məqsədi](#-layihənin-məqsədi)
- [Repozitoriyanın Strukturu](#-repozitoriyanın-strukturu)
- [Quraşdırma və İşə Salma](#-quraşdırma-və-işə-salma)
- [Test Dəstinin Tərkibi (15-20 Sual)](#-test-dəstinin-tərkibi-15-20-sual)
- [Qiymətləndirmə Metodologiyası (LLM-as-a-Judge)](#-qiymətləndirmə-metodologiyası-llm-as-a-judge)
- [Metriklər və Hesablama Qaydaları](#-metriklər-və-hesablama-qaydaları)
- [🛡️ Keyfiyyət Yoxlamaları və Tələlərin Həlli (Quality Checks)](#️-keyfiyyət-yoxlamaları-və-tələlərin-həlli-quality-checks)
  - [1. LLM-as-a-Judge Qərəzliliyi (Bias Mitigation)](#1-llm-as-a-judge-qərəzliliyi-bias-mitigation)
  - [2. Test Dəstinin Çirklənməsi (Data Contamination)](#2-test-dəstinin-çirklənməsi-data-contamination)
- [Lisenziya və Əlaqə](#-lisenziya-və-əlaqə)

# Layihənin Məqsədi
Süni intellekt sistemlərinin (məsələn, RAG və ya LLM Agent-lərin) istehsalat mühitinə (production) buraxılmasından əvvəl onların dəqiqliyini və etibarlılığını ölçmək vacibdir. Bu freymvork aşağıdakıları təmin edir:
1. **Standart və Kənar Halları (Edge Cases)** əhatə edən test dəstinin formalaşdırılması.
2. **LLM-as-a-Judge** konseptindən istifadə edərək açıq-uclu cavabların insan müdaxiləsi olmadan qiymətləndirilməsi.
3. Sistem resurslarının (**Latency**, **Token istifadəsi**, **Xərc**) real vaxt rejimində izlənilməsi.
