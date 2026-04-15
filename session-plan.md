# Bomb Lab Session Plan: Phases 3 & 4
## Enigma Club — Computer Architecture Lab Prep

---

## Quick Self-Study Guide (For You, the Instructor)

Before the session, spend about **45–60 minutes** refreshing yourself on these concepts:

**Essential GDB commands to remember:**
- `disas phase_3` — disassemble a function
- `break *0x1639` — set breakpoint at address
- `run` — start/restart the program
- `stepi` / `nexti` — step one instruction (into/over calls)
- `info registers` — see all register values
- `print $eax` — print a specific register
- `x/s 0x332f` — examine memory as a string
- `x/8w 0x31c0` — examine 8 words of memory (for jump table)

**Key x86-64 concepts students must know:**
- Registers: `%eax`, `%edi`, `%esi`, `%edx`, `%ecx`, `%rsp`
- Stack: `(%rsp)` is top of stack, `0x4(%rsp)` is next slot
- `lea` loads an *address*, not a value
- `cmp a, b` then `jg/jl/je` — compare and conditional jump
- `sscanf` return value in `%eax` = number of items successfully parsed

---

## Session Timeline (Your Part: ~40–50 minutes)

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Quick recap: GDB basics & how bomb phases work | 5 min |
| 0:05 | **Phase 3: Walkthrough** — switch/case concept | 20 min |
| 0:25 | **Phase 4: Walkthrough** — recursion (func4) | 20 min |
| 0:45 | Q&A + tips for approaching unknown phases | 5 min |

---

## Phase 3: The Switch Statement

### What's Happening (Big Picture)
Phase 3 implements a **switch statement**. It reads two integers, uses the first as a switch case selector, performs a chain of arithmetic, and checks if the second integer matches the computed result. There are **multiple valid answers** (one per case).

### Step-by-Step Teaching Script

#### Step 1: "What input does it expect?"
Show the `sscanf` call:
```
lea    0x1ccf(%rip),%rsi    # format string at 0x332f
call   sscanf
cmp    $0x1,%eax            # must parse MORE than 1 item
jle    explode_bomb
```
**GDB demo:** `x/s 0x332f` → shows `"%d %d"` — two integers.

Key insight: if sscanf returns ≤ 1, bomb explodes. So **two integers are required**.

#### Step 2: "What are the bounds on the first number?"
```
cmpl   $0x7,(%rsp)          # first number stored at (%rsp)
ja     explode_bomb          # if above 7 (unsigned) → boom
```
Then later:
```
cmpl   $0x5,(%rsp)
jg     explode_bomb          # if greater than 5 → boom
```
So first number must be **0 through 5**.

#### Step 3: "The jump table — this IS the switch statement"
```
mov    (%rsp),%eax           # load first number
lea    0x1b42(%rip),%rdx     # base address of jump table (0x31c0)
movslq (%rdx,%rax,4),%rax    # load offset from table[first_num]
add    %rdx,%rax             # target = base + offset
jmp    *%rax                 # jump to computed address
```
**GDB demo:** `x/8w 0x31c0` to show the jump table entries.

**Explain:** `table[i]` gives a relative offset. Add it to the table base to get the actual jump target. This is how C compilers implement `switch`.

#### Step 4: "Trace one case to find the answer"
Pick **Case 0** as example. It jumps to `0x168f`:
```
mov    $0xfb,%eax      # eax = 251
sub    $0x1ac,%eax     # eax = 251 - 428 = -177
add    $0xbd,%eax      # eax = -177 + 189 = 12
sub    $0x2b1,%eax     # ... keeps going through fall-through arithmetic
add    $0x2b1,%eax
sub    $0x2b1,%eax
add    $0x2b1,%eax
sub    $0x2b1,%eax     # final eax = -677
```
Then it checks:
```
cmp    %eax,0x4(%rsp)  # second input must equal eax
je     pass             # if equal → defused!
```
**Answer for case 0:** `0 -677`

#### Step 5: "How many valid answers are there?"
All 6 cases (0–5) are valid. Students only need ONE. Show them how to pick any case and trace the arithmetic.

**All valid answers for this bomb:**
| First | Second |
|-------|--------|
| 0 | -677 |
| 1 | -928 |
| 2 | -500 |
| 3 | -689 |
| 4 | 0 |
| 5 | -689 |

> **Teaching tip:** Have students verify `4 0` in GDB — it's the easiest to confirm since the arithmetic cancels out to zero.

---

## Phase 4: Recursion (Binary Search)

### What's Happening (Big Picture)
Phase 4 reads two integers, passes the first to a **recursive function** (`func4`) that implements a binary search pattern, checks that the return value equals 5, and also checks that the second integer equals 5.

### Step-by-Step Teaching Script

#### Step 1: "Same input format — two integers"
```
lea    0x1ba8(%rip),%rsi    # same "%d %d" format string
call   sscanf
cmp    $0x2,%eax            # must parse exactly 2
jne    explode_bomb
cmpl   $0xe,(%rsp)          # first number must be ≤ 14 (unsigned)
jbe    ok
call   explode_bomb
```
So: **two integers**, first one must be **0–14**.

#### Step 2: "The function call and its checks"
```
mov    $0xe,%edx        # third arg = 14
mov    $0x0,%esi        # second arg = 0
mov    (%rsp),%edi      # first arg = our input
call   func4            # result = func4(input, 0, 14)
cmp    $0x5,%eax        # result must equal 5
jne    explode_bomb
cmpl   $0x5,0x4(%rsp)   # second input must equal 5
je     pass
call   explode_bomb
```
Two conditions: **func4(x, 0, 14) must return 5** and **second number must be 5**.

#### Step 3: "Reverse-engineering func4 — it's a binary search"
Show them `func4` and convert it to C pseudocode on the board:
```c
int func4(int target, int lo, int hi) {
    int mid = lo + (hi - lo) / 2;

    if (mid > target)
        return 2 * func4(target, lo, mid - 1);
    else if (mid < target)
        return 2 * func4(target, mid + 1, hi) + 1;
    else  // mid == target
        return 0;
}
```

**Explain the assembly → C mapping:**
```
mov    %edx,%eax       # eax = hi
sub    %esi,%eax       # eax = hi - lo
mov    %eax,%ecx
shr    $0x1f,%ecx      # ecx = sign bit (handles negative division)
add    %eax,%ecx
sar    $1,%ecx         # ecx = (hi - lo) / 2
add    %esi,%ecx       # ecx = lo + (hi-lo)/2 = mid
```
This is the compiler's way of doing **signed integer division by 2**.

#### Step 4: "Trace the recursion tree"
Draw this on the board — call `func4(x, 0, 14)`:

```
func4(x, 0, 14) → mid = 7
  If x > 7: return 2 * func4(x, 8, 14) + 1

  func4(x, 8, 14) → mid = 11
    If x < 11: return 2 * func4(x, 8, 10)

    func4(x, 8, 10) → mid = 9
      If x > 9: return 2 * func4(x, 10, 10) + 1

      func4(x, 10, 10) → mid = 10
        If x == 10: return 0

Working back up:
  func4(10, 10, 10) = 0
  func4(10, 8, 10) = 2*0 + 1 = 1
  func4(10, 8, 14) = 2*1 = 2
  func4(10, 0, 14) = 2*2 + 1 = 5  ✓
```

**Answer:** `10 5`

#### Step 5: "How to find this without tracing every path"
**Pro tip for students:** The return value encodes the search path in binary.
- Going right (target > mid) adds a `1` bit → `2*result + 1`
- Going left (target < mid) adds a `0` bit → `2*result`
- Hitting the target returns `0`

Target value 5 = binary `101` → path is **right, left, right** → traces to x = 10.

---

## General Tips to Share with Students

1. **Always start with `objdump -d bomb | less`** to get the full disassembly. Search for `<phase_N>`.
2. **Use `x/s address`** in GDB to read format strings — tells you what input the phase expects.
3. **Set breakpoints BEFORE `explode_bomb`** calls: `break explode_bomb`. This is your safety net.
4. **Look for `sscanf`/`strtol`/`strings_not_equal`** — these reveal the input format.
5. **Recognize patterns:** switch statements have jump tables, recursion has a function calling itself, linked lists use pointer chasing.
6. **Use a solutions file:** `./bomb solutions.txt` — add each answer on a new line so you don't retype.
7. **Write pseudocode** as you read assembly — don't try to keep it all in your head.
