# Principle

Write statement by a clever mind with structure, intent.
Be simple, succinct, but lose no information.
Condense (think harder here) the idea.

1. Think deep to the root.
2. Think deep the communication structure to convey the root idea/concept/mechanism.
3. Organize the communication structure into the writing format.

# Goal Oriented and Orthogonal

Set the single goal for the audience. Contents must lead to the single goal.

Each document serves a distinct purpose with non-overlapping responsibilities.

- `DESIGN.md` describes what the system must achieve, the design decisions, and their rationale.
- `IMPLEMENTATION.md` explains how the current implementation works.
- `RUNBOOK.md` provides the procedures required to operate, maintain and troubleshoot the system.

Reference other documents rather than duplicating their content.

# Engineer Thought Process

Excellent Writing is Engineering of the Reader's Thought Process.

優れたWritingとは、著者の知識が読者の脳内でどのように再構築されるかを徹底的に考え、
読者が本質に到達するまでの思考経路を設計し、それを検証・改善することで最適化された、
著者の知識を読者が自然に追跡・再構築できる論理構造（Navigation)。


<table>
  <thead>
    <tr>
      <th>評価軸</th>
      <th>問い</th>
      <th>内容</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Intention</td>
      <td>テーマ（何を言いたい・伝えたい）</td>
      <td>
        <p>
          Reader must be able to recognize the Intention of the author;
          the understanding the author intends to establish.
          That intention drives the conclusion, structure, navigation, and style.
        </p>
        <p>
          The <strong>actionable</strong> conclusion must come first.
          Then the cause/effect mechanism and evidences that supports the logic.
          Otherwise, violates Focus, Economy, and Coherence all together.
        </p>
      </td>
    </tr>
    <tr>
      <td>Focus</td>
      <td>唯一のテーマを押さえ続けているか。</td>
      <td>
        <p>
          「コレ、そしてコレだけ」という意図 (Intention) が明確であること。
          コレもアレもソレもは著者に意図がない証左で読む価値はない。
        </p>
      </td>
    </tr>
    <tr>
      <td>Intuition</td>
      <td>
        まず概念、アイデアを直感的に理解可能な形で示しているか。<br>
        Intuition before formalism — 形式より先に直感。<br>
        It is a mandatory design principle to form the intuition first.
        Because Intuition engineers the understanding of formalism.
      </td>
      <td>
        <p>
          Essence First — 本質を先に提示する。
        </p>
        <p>
          何を解決しようとしているのか。なぜ必要なのか。
          これを説明せずに定義や数式を始めない。
        </p>
        <p>
          数学的定義や証明は、何を意味しているのかという直感が
          確立した後に導入する。
        </p>
        <p>
          「結局この文書は一言で何？」に答えられないなら、
          その文書は読者に価値がない。
          そしてそれは真っ先に提示されるべき。
        </p>
        <p>
          全確率の法則 (Law of Total Probability in Statistic) なら、
          最初にこう説明できるはず。
          そしてコレこそが最初に定義すべき核心。
          その後で記号と数式を導入すればよい。
        </p>
        <p>
          事象の確率は、その事象を重複のない複数の場合に分解して、
          それぞれの確率を足すことで求められる。
        </p>
      </td>
    </tr>
    <tr>
      <td>Integrity</td>
      <td>
        Conceptual integrity is about Representation consistency invariant.<br>
        記号、言葉、概念が正確かつ厳密に定義されているか。
      </td>
      <td>
        <p>
          Unnecessary symbolic variation imposes cognitive translation costs.
        </p>
        <p>
          思考・概念は言葉によって導かれる。
          記号/用語は一貫した論理で正しく定義されていること。定義されていないものは使わない。
        　でなければ不要な翻訳思考コストを強いる。
        </p>
        <p>
          同じ概念を異なる記号で表さない。同じ概念は同じ表記を用い、異なるなら異なる表記を使う。
        </p>
        <p>
          異なる記号を導入するなら、「異なっていなければならない」MUST な根拠がある。
        </p>
        <p>
          これは単なる表記の好みではなく、読者が概念を正しく理解するための設計原則。
        </p>
      </td>
    </tr>
    <tr>
      <td>Compression</td>
      <td>
        伝えるべきアイデアが凝縮されているか。<br>
        Compression without information loss — 本質を失わない圧縮
      </td>
      <td>
        <p>
          重要なのは文字数の最小化ではなく、理解に必要な認知努力の最適化。
        </p>
        <p>
          長く説明することが丁寧なのではない。
          余計な概念を削り、理解に必要なものだけを残す。
        </p>
        <p>
          例えば Stephen Hawking の「A Brief History of Time」。
          タイトル自体が「時間とは何か、その始まりと終わりを含めて
          宇宙を理解する」という本の内容をわずか５つの単語で極限まで圧縮。
        </p>
        <p>
          膨大な概念を少数の言葉に凝縮しながら、
          読者に知的な方向性を与えている。
        </p>
      </td>
    </tr>
    <tr>
      <td>Coherence</td>
      <td>
        論理が途切れずにつながっているか。<br>
        Cognitive Continuity — 思考の連続性
      </td>
      <td>
        <p>
          Navigation＝自然に追跡できる順序構造 (logical order) が
          設計実装されている。
        </p>
        <ul>
          <li>
            Central concept first; introduce other concepts only to
            explain or substantiate it.
          </li>
          <li>
            Symbol (言葉、記号、図) とその位置は、その言葉、その位置、
            その繋がりでなければならない意図が設計・実装・検証されている。
          </li>
          <li>
            Diagram であれば上下左右の方向性に明確な意図が
            設計・実装・検証されている。
          </li>
          <li>
            Style: 質問なのか、意見表明なのか、説明なのか。
          </li>
        </ul>
        <p>
          読者に説明されていない論理的な橋を架けさせない。
        </p>
        <p>
          「文章のベクトル軌跡」
          （Chunking のアルゴリズムでどうやったら意味のまとまりとしての
          Chunk を切り出せるか考えていた時のもの）。
        </p>
        <p>
          文章は読者の思考を意味空間の中で移動させるもの。
        </p>
        <ul>
          <li>
            <strong>Semantic Vector Trajectory:</strong>
            段落から段落への意味的な移動。
          </li>
          <li>
            <strong>Relative Discourse Motion:</strong>
            直前の議論からどの方向に、どれだけ思考が移動したか。
          </li>
          <li>
            <strong>Semantic Accelerometer:</strong>
            話題や論理の方向転換がどれほど急激か。
          </li>
          <li>
            <strong>Semantic Islands and Bridges:</strong>
            異なる概念の間に、理解をつなぐ橋が存在するか。
          </li>
        </ul>
        <p>
          重要なのは、話題が変わること自体が悪いのではなく、
          読者がその移動の理由を追跡できるかという点でした。
        </p>
        <p>
          今回の Pearl の説明は、まさにその例です。
          式 (1.4) では A と B が排反であることを前提にし、
          式 (1.5) では A と B を任意の事象として再利用しています。
        </p>
        <p>
          数学的には正しくても、読者の頭の中では、
          A と B の関係について理解を組み直す必要が生じます。
          これは文章の semantic transition の設計問題として分析できます。
        </p>
      </td>
    </tr>
    <tr>
      <td>Technique</td>
      <td>最も効率的で最適化された媒体や手段を使っているか</td>
      <td>
        <p>
          一目で伝えられるなら言葉で説明しない。
          Picture - worth 1000 words。
        </p>
        <p>
          Structured - テーブルやリストで一覧で。
        </p>
        <p>
          具体性：抽象化は具体から始まる。
        </p>
        <p>
          抽象概念だけ並べ立て（数式列挙が最たる例）ず、
          抽象概念がいかに具体例から導かれるか、
          適用される火を示している。
        </p>
      </td>
    </tr>
    <tr>
      <td>Economy</td>
      <td>不必要な認知負荷を排除しているか。</td>
      <td>
        <p>
          優れた文章は読者に不要な推論を強いないが、
          読者自身が行うべき本質的な推論や再構築の過程は
          奪うわけではない。
        </p>
      </td>
    </tr>
    <tr>
      <td>Insight</td>
      <td>読後に本質的な理解が残るか。</td>
      <td>
        <p>
          再構築された理解が読者の脳にコミットして
          更なるアイデアや理解をもたらさない意味はない。
        </p>
      </td>
    </tr>
  </tbody>
</table>


# Design the reader’s path

1. **Set the goal.** Name the reader, what they already know, and what they should be able to explain or do after reading.
2. **Try a few outlines.** Gather the facts, actions, reasons and examples that might help. Arrange them in different orders. One outline might open with the reader’s first action, another with a worked result.
3. **Cut until something breaks.** For each outline, set aside repetition and details that serve another goal. Keep cutting until the reader can no longer tell what to do next, why it matters, how to do it, or how to recognise the result.
4. **Restore what answers the question.** Name the gap each cut exposed and put back the smallest detail that closes it, where the reader needs it. Read the outline again.
5. **Choose one path.** Walk through each outline from the reader’s starting point. Can they explain the idea accurately and carry out the task without guessing? Of the outlines that pass, publish the one that takes the least effort to follow.

# Checklist

| Criterion    | WHAT must be guaranteed                                                                      |
|:-------------|:---------------------------------------------------------------------------------------------|
| Intention    | Conclude what to understand right at the start.                                              |
| Focus        | Remain engineered toward the understanding.                                                  |
| Intuition    | Essential conceptual model before formal representation.                                     |
| Integrity    | Concepts with consistent meanings and representations throughout the document.               |
| Coherence    | Engineered progression of thought without unexplained conceptual or logical discontinuities. |
| Compression  | Minimum representation with complete information.                                            |
| Economy      | Minimum cognitive effort required.                                                           |
| Technique    | Optimal Representation to engineer the understanding.                                        |
| Insight      | Reader emerges with the understanding reconstructed.                                         |



---

## Example: Design Policy Structure

Use the following structure when writing design policies.

```
Shell Scripting
Namespace

Objective
Avoid function name conflicts when shared-tool is sourced into other repositories.

Policy
Sourceable shell modules must use the namespace

<category>_<service>_<verb>[_<object>]

in both filenames and function names.

Constraint
Shell functions share a single global namespace when scripts are sourced.

Failure Mode
Without deterministic naming, functions from different modules can override each other when multiple files are sourced in the same shell process.

This commonly occurs because shared-tool is reused across repositories, often as a git submodule.

Scope
shared-tool contains two types of shell scripts:

scripts executed directly
scripts sourced as reusable modules

Only sourced modules follow the namespace convention.

Convention

File
_<category>_<service>.sh

Function
_<category>_<service>_<verb>[_<object>]

Example

_aws_s3.sh

_aws_s3_upload
_aws_s3_download
_aws_s3_sync_bucket

Result
shared-tool can be safely sourced by any repository without introducing function name conflicts.
```

Structure Explanation

- **Objective** — states the problem being solved
- **Policy** — the rule developers must follow
- **Constraint** — system property that requires the rule
- **Failure Mode** — what breaks if the rule is ignored
- **Scope** — where the rule applies
- **Convention** — naming or structural pattern
- **Example** — concrete illustration of the rule
- **Result** — outcome when the rule is followed

---
# Terminology

## Test

1. Validate - Fit for Purpose. Assure what we do has real world value added.
2. Verify - Conformance and Compliance. Assure AS IS complies with TO BE. (Requirement testing)

### Validation
Confirm the system solves the real problem.

Comparison:
User need ↔ System behavior

Typical methods:

- user acceptance
- real-world usage
- product evaluation
- field testing

Question it answers:
“Does this actually solve the user’s problem?”

Example
Confirm that the namespace convention actually prevents conflicts across repositories.

### Verification
- tests
- formal checks
- reviews
- static analysis

Question it answers:
“Did we build it according to the spec?”

Example
Spec: function must follow <category>_<service>_<verb>
Verify: check all functions follow the rule.

---


# Problem Solution and Report

The core of a problem is `cause-effect mechanism`.
Symptoms (input to output correlations) must clue to the hypothesis to the mechanism.
The hypothesis is only solid when no more 'why' and 'so what'.


## DO Not

* Problem report as a dumped list of symptoms, to which we can only ask "so what?"
* Symptom presented as the cause.

Example Problem Statement

> Effect: In a CI, Terraform tried to upload a Lambda Layer ZIP package that had not been built.
> Cause: A Python runtime change updated the AWS layer’s metadata, but did not trigger rebuilding its ZIP.

We can still ask 'why python runtime change did not trigger rebuild?'. It names a symptom, not the root cause.

## DO

> Effect: In a CI, Terraform tried to upload a Lambda Layer ZIP package that had not been built.
> Cause: The layer’s rebuild trigger omitted ```runtime = var.runtime``` to tell Python 3.12 runtime change.

The **Omission** was the root cause which can cause no further 'why' except human errors by nature.
