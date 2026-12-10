# cpp-hello-world
Test Workflows



# Theorieaufgaben

## 1. Workflow, Job und Step

### 1.1 Begriffe erklären

- **Workflow:** Ein automatisierter Ablauf, der durch ein Ereignis (z. B. Push oder Pull Request) gestartet wird. Ein Workflow besteht aus mehreren Jobs.
- **Job:** Ein Arbeitsauftrag innerhalb eines Workflows. Ein Job besteht aus mehreren Steps und wird standardmässig parallel zu anderen Jobs ausgeführt.
- **Step:** Ein einzelner Arbeitsschritt innerhalb eines Jobs. Steps werden nacheinander ausgeführt und können beispielsweise Befehle oder Skripte ausführen.

### 1.2 Success und Failure

**1. Unter welcher Bedingung wird ein Workflow Run als `Success` gekennzeichnet?**

Wenn alle Jobs und deren Steps erfolgreich abgeschlossen wurden.

**2. Unter welcher Bedingung wird ein Workflow Run als `Failure` gekennzeichnet?**

Wenn mindestens ein Job oder Step fehlschlägt und dadurch der Workflow fehlschlägt.

---

## 2. Include, Variablen und Bedingungen

### 2.1 Unterschied zwischen Workflow- und Job-Variablen

**Variable auf Workflow-Ebene:**

Eine Variable, die ausserhalb der Jobs definiert wird, ist für alle Jobs und deren Steps verfügbar.

**Variable auf Job-Ebene:**

Eine Variable, die innerhalb eines Jobs definiert wird, ist nur für diesen Job und dessen Steps verfügbar.

**Unterschied:**

- Workflow-Ebene: Gilt für den gesamten Workflow.
- Job-Ebene: Gilt nur für einen bestimmten Job.

Eine Variable auf Job-Ebene überschreibt eine gleichnamige Variable auf Workflow-Ebene innerhalb dieses Jobs.

### 2.2 Wiederverwendbare Workflows (Include)

Mit `workflow_call` kann ein Workflow so definiert werden, dass er von einem anderen Workflow aufgerufen werden kann.

Mit `uses` wird ein wiederverwendbarer Workflow eingebunden.

Dadurch können Workflows mehrfach verwendet werden, ohne den gleichen Code kopieren zu müssen.

### 2.3 Variablen und GitHub-Kontexte

GitHub Actions stellt vordefinierte Variablen und Kontexte zur Verfügung, mit denen Informationen über das Repository und den aktuellen Workflow abgefragt werden können.

| Variable | Bedeutung |
|---|---|
| `${{ github.repository }}` | Name des Repositories inklusive Besitzer |
| `${{ github.ref_name }}` | Name des aktuellen Branches |
| `${{ github.workflow }}` | Name des aktuellen Workflows |
| `${{ github.job }}` | ID des aktuellen Jobs |

### 2.4 Bedingungen mit `if`

Mit `if` können Bedingungen für die Ausführung eines Jobs oder Steps definiert werden.

Beispielsweise kann ein Job nur auf einem bestimmten Branch ausgeführt werden.

`github.ref` enthält den vollständigen Namen des aktuellen Branches, beispielsweise `refs/heads/deployment`.

Ein Job mit der Bedingung `if: github.ref == 'refs/heads/deployment'` wird somit nur auf diesem Branch ausgeführt.

Wird die Bedingung nicht erfüllt, wird der Job übersprungen (`Skipped`). Das bedeutet nicht automatisch, dass der gesamte Workflow fehlschlägt.

---

## 3. Wichtige Begriffe

| Begriff | Bedeutung |
|---|---|
| `workflow` | Gesamter automatisierter Ablauf |
| `jobs` | Arbeitsaufträge innerhalb eines Workflows |
| `steps` | Einzelne Arbeitsschritte eines Jobs |
| `runs-on` | Legt den Runner fest |
| `needs` | Definiert Abhängigkeiten zwischen Jobs |
| `run` | Führt einen Shell-Befehl aus |
| `uses` | Verwendet eine Action oder einen wiederverwendbaren Workflow |
| `workflow_call` | Ermöglicht das Aufrufen eines Workflows durch einen anderen Workflow |
| `env` | Definiert Umgebungsvariablen |
| `if` | Definiert eine Ausführungsbedingung |
| `container` | Führt einen Job in einem Container aus |
| `image` | Legt das verwendete Container-Image fest |

## 4. Merksätze

- Jobs werden standardmässig parallel ausgeführt.
- Mit `needs` können Jobs voneinander abhängig gemacht werden.
- Steps innerhalb eines Jobs werden nacheinander ausgeführt.
- Mit `if` kann gesteuert werden, wann ein Job ausgeführt wird.
- Mit `workflow_call` können Workflows wiederverwendet werden.
- Workflow-Variablen gelten für alle Jobs, Job-Variablen nur für den jeweiligen Job.
- Mit `container.image` kann ein Docker-Image für einen Job festgelegt werden.