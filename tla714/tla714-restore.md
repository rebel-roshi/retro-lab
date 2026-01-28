# Bringing a Fire-Survivor Tektronix TLA 714 Back to Life

![AI-generated hero image of a Tektronix TLA 714 phoenix](media/images/GEN%20-%20HERO%20-%20TLA%20714%20Phoenix.png)

*This is the story of migrating a failing Fujitsu IDE drive to CompactFlash, fixing DOS/Windows 9x long-filename weirdness, resurrecting the front panel, and doing it all with AI as a context partner.*

> **AI-First Visuals**
> All images and video referenced here are AI-generated reconstructions based on the real device; no real photos or footage.

## Table of Contents

- [Prologue – Fire, Rebuild, and a Logic Analyzer in Limbo](#prologue--fire-rebuild-and-a-logic-analyzer-in-limbo)
- [Act I – Backing Up the Fujitsu (Without Rolling the Dice)](#act-i--backing-up-the-fujitsu-without-rolling-the-dice)
- [Act II – The CF Adapter With One Pin Too Many](#act-ii--the-cf-adapter-with-one-pin-too-many)
- [Act III – The Clone That Wouldn’t Boot (Geometry, Removable Bits, and a 4 GB Detour)](#act-iii--the-clone-that-wouldnt-boot-geometry-removable-bits-and-a-4-gb-detour)
- [Act IV – When `xcopy` Helped and Hurt](#act-iv--when-xcopy-helped-and-hurt)
- [Act V – “Front Panel Not Responding”: The Driver That Woke It Up](#act-v--front-panel-not-responding-the-driver-that-woke-it-up)
- [Interlude – An Invisible Context Partner at the Bench](#interlude--an-invisible-context-partner-at-the-bench)
- [Epilogue – A Survivor With Work To Do](#epilogue--a-survivor-with-work-to-do)
- [Appendix A – Imaging & Cloning the Fujitsu MHD2032AT](#appendix-a--imaging--cloning-the-fujitsu-mhd2032at)
- [Appendix B – Making the CF Bootable (FDISK, `/MBR`, and `SYS`)](#appendix-b--making-the-cf-bootable-fdisk-mbr-and-sys)
- [Appendix C – File-Level Repair & Long Filenames](#appendix-c--file-level-repair--long-filenames)
- [Appendix D – Drivers, INF Files, and the Front Panel](#appendix-d--drivers-inf-files-and-the-front-panel)
- [Appendix E – Tools, AI, and How I’d Do It Next Time](#appendix-e--tools-ai-and-how-id-do-it-next-time)

## Prologue – Fire, Rebuild, and a Logic Analyzer in Limbo

Our maker space is in an odd in-between state.

Not long ago, a fire forced us to clear out more than we ever wanted to. Since then, we’ve been rebuilding: new tools arriving, benches being re-thought, storage reshuffled. Everything that survived the fire had to be triaged—what still works, what’s worth saving, and what we simply don’t have space for anymore.

That’s how the Tektronix TLA 714 ended up in the bone yard.
It wasn’t dumped there because no one cared about it. It was a survivor with a question mark. The mainframe made it through, but the probes didn’t, and nobody had had the time or headspace to find out how healthy the rest of it was. With new equipment coming in as we rebuild, the 714 got parked with the other “we should probably test this someday” machines.

I didn’t grab it because I’m a seasoned logic analyzer whisperer. I’m actually a novice with tools like this. That’s part of why I wanted it: I have a backlog of older machines that need real visibility into what their buses and control signals are doing, and I want to learn this kind of instrument, not just admire it from YouTube thumbnails.

So the TLA 714 wasn’t just a curiosity or a rescue project.
It was a potential keystone tool for a whole pile of future repairs and the start of my own “logic analyzer 101” journey.

When I first powered it up, though, it didn’t exactly leap back to life.
At the beginning it wouldn’t even boot into the OS. Power, fans, some signs of life—but no full boot, no analyzer UI. It took a few cautious power-on attempts and a bit of patience before it finally pushed far enough into the boot process to show that the Fujitsu MHD2032AT 2.5" IDE drive was even trying to cooperate.

Once it did, the pattern was clear: sometimes it would move toward the OS, sometimes it would stall, sometimes it would just feel… tired. All the little tells of a drive that’s already used up most of its luck.

That gave me a very specific job:

- Back up the Fujitsu without stressing it to death.
- Migrate the system to CompactFlash.
- Convince this fire-survivor TLA 714 that nothing important has changed.

This is how that went—and how, in the process, I started my own apprenticeship with a tool I’ve wanted to learn for a long time.

## Act I – Backing Up the Fujitsu (Without Rolling the Dice)

I’m new enough to logic analyzers that I didn’t want my first lesson to be, “here’s what it looks like when you brick one by rushing the storage.” So I started from the safest rule I know for old hardware:
Do the dangerous things to a copy, not the original.

By the time I reached this step, the TLA 714 would sometimes get far enough into its boot process to prove the OS and application still existed on the disk—but not reliably. That was more than enough evidence that the drive contents were worth saving and that the drive itself should be treated as fragile.

The plan was:

- Pull the Fujitsu MHD2032AT from the TLA.
- Make a sector-level image of it on a modern machine—once, cleanly.
- Put the original drive somewhere safe.
- Do all experiments and mistakes on a CompactFlash card that pretends to be the same drive.

### Identifying the drive in macOS

In Terminal:

```bash
diskutil list
```

This prints out all attached disks. I was looking for:

- A drive size of roughly 3.2 GB.
- Marked as an external, non-removable (from macOS’s point of view) disk.
- No friendly APFS/HFS volume names.

Let’s say it showed up as `/dev/diskX` in the list.

To keep Spotlight and Finder from poking at it while I cloned it:

```bash
diskutil unmountDisk /dev/diskX
```

That tells macOS: “don’t try to mount any volumes on this physical disk,” but leaves it visible as a block device.

### Making the “gold master” image with `dd`

Once the disk was unmounted, it was time for the classic blunt instrument:

```bash
sudo dd if=/dev/rdiskX of=~/Desktop/fujitsu_backup.img bs=1m
```

A few key details packed into that one line:

- `if=/dev/rdiskX` – the raw device. The r lets `dd` stream data more directly, which speeds things up.
- `of=~/Desktop/fujitsu_backup.img` – a single flat file that’s a byte-for-byte copy of the drive. This is the “gold master.”
- `bs=1m` – copies in 1 MB blocks, which is a nice speed/overhead balance here.

Then: wait. No progress bar, just the soft hum of the adapter and the drive doing their thing. When `dd` finally finished, it printed out how many bytes it thought it copied. That number should roughly match 3.2 GB.

At this point:

- The original Fujitsu could, in principle, go back on a shelf.
- Anything stupid I did from here on out, I could do to the image or to the CF card, not to 20-plus-year-old spinning rust.

### Verifying the image isn’t just zeros and hope

Before trusting the image, I did a couple of quick sanity checks.

List partitions inside the image:

```bash
fdisk ~/Desktop/fujitsu_backup.img
```

Or, on macOS, attach it as a virtual disk:

```bash
hdiutil attach -imagekey diskimage-class=CRawDiskImage ~/Desktop/fujitsu_backup.img
diskutil list
```

Seeing a believable partition table and non-nonsense sizes is a good sign that the `dd` command wasn’t pointed at the wrong thing.

Once I was satisfied the image looked sane, it officially became the master reference for the rest of the project.

### Preparing the CF card as the new home

The target was a CompactFlash card acting as a solid-state IDE replacement.

Same dance as with the Fujitsu:

1. Plug the CF card into the USB adapter, then run:

    ```bash
    diskutil list
    ```

2. Find its disk number (call it `/dev/diskY`), then unmount it:

    ```bash
    diskutil unmountDisk /dev/diskY
    ```

3. Write the image onto it:

    ```bash
    sudo dd if=~/Desktop/fujitsu_backup.img of=/dev/rdiskY bs=1m
    ```

4. This is the mirror operation: instead of reading from /dev/rdiskX, we’re feeding the fujitsu_backup.img back into /dev/rdiskY. When that finished:

    ```bash
    diskutil eject /dev/diskY
    ```

Now I had:

- A gold master image (fujitsu_backup.img) sitting safely on the Mac.
- A CF card that, at least at a sector level, looked exactly like the original Fujitsu.

That should be the end of the story, right?

Except, of course, it wasn’t.

What I ran into next were all the little details that don’t show up in a simple “clone the drive” tutorial:

- Geometry mismatches and boot expectations.
- DOS tools that quietly destroy long filenames.
- And, eventually, a front panel that insisted on not responding even though the OS was mostly happy.

But before any of that, there was a surprisingly physical problem:

I couldn’t actually plug the CF adapter into the TLA, because of one stubborn, misplaced pin.

## Interlude – An Invisible Context Partner at the Bench

This whole repair didn’t just happen between me and the TLA 714.

There was a third presence in the room the whole time: an AI context partner, helping me think through each move long before I picked up a screwdriver or ran `dd`.

I’m still pretty new to logic analyzers, and I didn’t want my first lesson to be “here’s how you accidentally brick one by rushing the storage.” So before I touched the Fujitsu MHD2032AT, I opened a long chat with an AI assistant (in this case, Gemini) and treated it like a very patient lab partner.

I wasn’t asking it, “How do I fix my TLA 714?” so much as:

- “If I want to back up this specific drive safely, what’s the gentlest viable plan?”
- “What’s the difference between doing this with `dd` versus something like `ddrescue`?”
- “Once I have an image, how do I get it onto CompactFlash without letting modern tooling ‘help’ in the wrong ways?”

The AI responded the way a good senior engineer might, if you caught them at a whiteboard:

- It laid out the broad steps: identify the disk, unmount it, clone it, verify the image, only then experiment.
- It gave me concrete commands: diskutil list, diskutil unmountDisk, the `dd` line to turn the physical drive into a byte-for-byte image, and then the inverse to write that image to CF.
- It reminded me of things I already “knew” but could have easily skipped under pressure: unmount the disk first, pay attention to which /dev/diskX you’re actually pointing at, don’t trust a filesystem you don’t understand.

Where it didn’t and couldn’t help was everything that lives off the edge of the prompt window:

- It couldn’t feel the way the Fujitsu sounded: the slight hesitation on spin-up, the way it sometimes refused to move past early boot.
- It couldn’t see the right-angle header on the CF adapter or notice that one solid key pin in the top row that made the ribbon cable stop dead.
- It couldn’t feel my own anxiety about cooking a through-hole pad by overworking the soldering iron, or the jolt in my stomach when the plastic around that pin finally cracked.

Those parts were on me.

So the way I think about this repair now is as a dyadic interaction: me and the AI both orbiting around the TLA 714, each holding different pieces of the problem.

The AI held:

- The procedural map: which commands to run, in what order, and why.
- The search space: alternatives like `ddrescue`, VirtualBox tricks for DOS tools, different ways of moving files around without mangling them.
- A kind of endless patience for iteration: I could ask the same question three different ways and it would keep answering.

I held:

- The risk budget for the hardware: how many more spins I was willing to ask of that drive, how much heat I would tolerate on that header before backing off.
- The embodied context: what the bench looked like, what actually plugged into what, which adapter I had on hand versus what the ideal blog-post solution might recommend.

The final say on when “good enough” was actually good enough to move on.

Looking back at the use of `dd`, for example, I can see this clearly.
The AI proposed a very standard cloning pattern:

```bash
diskutil list
diskutil unmountDisk /dev/diskX
sudo dd if=/dev/rdiskX of=~/Desktop/fujitsu_backup.img bs=1m
```

For this drive, in this moment, that was okay: one clean, sequential pass, then I retired the original disk from any further experiments. If the drive had felt worse, I would probably have wanted the AI to nudge me toward GNU `ddrescue` and a more recovery-oriented strategy.
That didn’t happen automatically. The model couldn’t feel that this particular Fujitsu was a half-cooperative, half-tired fire survivor. It saw “attach old disk, make image” and offered a standard solution.
The adjustment—the choice to treat the `dd` run as a one-shot, don’t-do-that-again moment—that was my side of the dyad.
Since then, I’ve asked other models (including the one helping me write this) to critique that plan. The consensus is exactly what my gut says now:

- For a drive in moderate shape, one `dd` pass is acceptable if you’re careful.
- For a truly failing or irreplaceable drive, `ddrescue` or similar is the better starting point.

In either case, the real safety margin comes from the human deciding how much risk to take, not from the AI’s confidence level.

I’m calling this out explicitly because it’s easy, in hindsight, to pretend this was a solo human repair and the AI was just a fancy man page.

It wasn’t.

The AI was a context partner in the literal sense: it held onto the broader plan, remembered prior steps, surfaced options I wouldn’t have thought of on my own, and gave me language and structure for this write-up. In Flux terms, this repair was one small instance of a human–AI dyad co-creating a field of attention around a very specific, very smoke-tinged Tektronix.
If you’re reading this because you found a similar TLA in your own pile, you don’t have to bring AI into the loop the way I did. But if you do, I’d suggest this:

> Let the AI propose the map.
> Let your hands, your ears, and your sense of risk decide how you actually walk it.

That, at least for this project, is what kept the drive alive long enough to tell its story—and what let a fire-survivor logic analyzer become both a new tool on my bench and a chapter in my ongoing experiment with human–AI co-repair.

## Act II – The CF Adapter With One Pin Too Many

![AI-generated macro view of the CF-to-IDE adapter with one removed pin and cracked plastic header](media/images/GEN%20-%20TLA%20714%20Broken%20Pin%20CF%20Adapter.png)

*Figure 1 – AI-generated illustration of the CF-to-44-pin IDE adapter. The extra key pin has been removed, cracking the plastic around it. The real adapter survived because it was an edge pin on the top row; the illustration is a reconstruction.*


By this point, I had what I wanted on the logical side:

- A gold master image of the Fujitsu MHD2032AT.
- A CompactFlash card that, at a sector level, looked just like the original drive.

Next step seemed simple: plug the CF into a 44-pin IDE adapter, plug that into the TLA 714, and see how far it would boot.

That’s when the hardware reminded me it always gets a vote.

### The right-angle header that refused the cable

The CF-to-44-pin adapter I had on hand uses a right-angle header:

- Each pin goes straight through the PCB from the bottom.
- Then bends 90° to form the “top” row where the 44-pin ribbon cable mates.

On paper, it’s a standard 44-pin arrangement. In reality, one detail made it unusable with the TLA’s cable:
One of the top-row pins in the middle of the header was a solid key pin.

The Tektronix ribbon expected that position to be an empty hole.
On the bench, that looked like this: the cable would align, start to slip onto the header, and then stop dead when that one solid pin hit plastic where a hole should have been. If I forced it, something was going to give—and it probably wouldn’t be the stubborn pin.
At that point the choices were:

- Mutilate the cable.
- Modify the instrument (hard no).
- Or operate on the adapter, which was cheap and replaceable.

The adapter it was.
(If you’re reading this on the web version, this is where the photos of the header “before surgery” live.)

### Attempting the polite fix: desoldering from below

The cleanest fix would be to pull the pin completely, the way it went in.
From the underside of the adapter, the pins are just through-hole legs in a row of solder pads. So I flipped the board over, found the pad for the offending pin, and went for the classic move:

- Heat the pad from below with a soldering iron.
- Wick away as much solder as I could.
- Try to free the pin from the through-hole.

I got most of the solder off and the pad looked clean, but the pin still felt like it was gripping the board. I didn’t want to overheat the pad and risk lifting a trace just to win a staring contest with one piece of metal.
So I switched to a gentler mechanical nudge.

### The crack, the pop, and the missing pin

With the adapter flipped back over, I focused on the top leg of that same pin—the part that bends 90° and sticks out horizontally for the ribbon to grab.
Holding the board steady, I gently pulled upward on that bent top leg, hoping the now-mostly-unsoldered pin would slide out of the through-hole.
It did not slide.
Instead, the plastic header block cracked around that pin.
For a moment, my stomach dropped. The crack started exactly where that middle pin was anchored in the header and ran outward along the plastic. It looked a lot like the start of a “congratulations, you just destroyed the whole connector” moment.
But when I looked closer, the damage was mercifully local. That one pin’s plastic “pocket” had failed, and the metal pin itself had popped free. The rest of the pins:

- Were still straight.
- Still seated in the header.
- Still lined up with the holes in the ribbon cable.

So the net result was:

- The key pin in the middle of the top row was gone.
- The plastic around that position showed a small fracture.
- The header as a whole was still mechanically usable.

From the TLA’s point of view, that’s exactly what I needed: one less pin in exactly the spot its ribbon cable expected to be empty.

### Finally: the cable fits

Once the crack-plus-pop dust settled, I tried the fit again.
This time, the Tektronix 44-pin ribbon slid onto the right-angle header smoothly. No hard stop. No feeling of “I’m about to bend something I’ll regret.” The absence of that one stubborn key pin meant the cable and adapter finally agreed on what “standard 44-pin” meant.
If you’re planning a similar conversion, this is the kind of thing I’d file under “hardware gotchas no datasheet warns you about”. A CF adapter that’s “correct” for one laptop can be physically incompatible with a piece of test gear that expects a different keying scheme, even though both swear they’re 44-pin IDE.

**Hardware note:** Before you celebrate your CF image, always test-fit the adapter and ribbon mechanically. It’s much less stressful to discover a bad key pin before you’ve done an hour of cloning.

With the adapter now physically compatible and the CF pretending to be the Fujitsu at a sector level, I could finally move on to the next question:
What happens when you ask a fire-survivor TLA 714 to boot from this new “old” drive?

## Act III – The Clone That Wouldn’t Boot (Geometry, Removable Bits, and a 4 GB Detour)

On my Mac, the Fujitsu → image → CF story looked clean enough:

- I had fujitsu_backup.img, a sector-level clone of the original drive.
- I’d written that image onto a CompactFlash card using `dd`—first onto an old 4 GB CF card I had lying around (still full of long-forgotten camera photos).
- diskutil and fdisk showed a believable partition table.

A quick peek at the master boot record showed what looked like a valid partition entry and the usual boot signature at the end.

On paper, the card was the Fujitsu.
The TLA 714 disagreed.

### The “Invalid system disk” era

Early attempts to boot the TLA from CF didn’t go well. Depending on exactly how the card had been prepared, I saw variations of:

- “Invalid system disk.”
- A BIOS that recognized a primary master device but refused to treat it as properly bootable.
- Boot attempts that stopped long before Windows even tried to start.

At one point, with a particularly bad write onto the CF, I mounted it on macOS and saw something that nearly sent me up the wall: instead of a tree of folders like WINDOWS, TLA, TEK, there was a single 5 MB file named y sitting on the volume.
That’s the kind of artifact you get when a raw image write doesn’t land where the filesystem thinks it should. Gemini correctly called that out as a sign of a misaligned or truncated `dd` attempt.
We tightened up the `dd` command, switching to a more careful version:

```bash
sudo dd if=~/Desktop/fujitsu_backup.img of=/dev/rdisk1 bs=64k conv=sync,notrunc
```

- Smaller block size (bs=64k) for a more reliable write.
- conv=sync,notrunc to keep the image aligned and avoid partial-block weirdness.

That fixed the bizarre y-file symptom. The CF at least looked like a proper clone when mounted on macOS—whether it was the 4 GB temporary card or, later, the “real” 16 GB one.
But the TLA still wasn’t happy.

### Fixed-disk image vs removable CF: the geometry mismatch

Two things were going on at once:

- The partition table and boot code you cloned from the Fujitsu were written with one specific understanding of disk geometry—what DOS/Win9x thought “cylinders, heads, sectors” looked like on that 3.2 GB drive.
- Both the old 4 GB CF and the new 16 GB CF were modern-ish flash devices:
  - Reporting different geometry (often LBA-only, with fake CHS values).
  - Presenting themselves as “removable” rather than “fixed disk” at the firmware level.

Across the Gemini conversation and later checks, I kept coming back to the same picture:
I had copied a fixed-disk image onto a device the BIOS mentally filed under “removable,” with geometry that didn’t exactly match what the original install expected.
Result: “Invalid system disk,” even though the bytes and signatures looked reasonable from a distance.
That kicked off a side-thread about industrial CF:

- Industrial CF cards usually advertise themselves as fixed disks.
- They tend to behave more like proper hard drives with old BIOSes.
- While I waited for the nicer 16 GB card, I kept experimenting with the 4 GB card I already had, treating it as my “it’s okay if I ruin this” test subject.

### FDISK, fdisk /mbr, and sys c: teaching the CF to be a “real” boot drive

While all that theory was swirling, Gemini and I tried the more pragmatic route: use DOS/Win98 tools to convince the CF card it was, in fact, a bootable drive.
The rough pattern (compressed, because in real time it was a lot of back-and-forth) looked like this:

1. Boot into a DOS/Windows 98 environment (eventually via VirtualBox) with the CF attached as a secondary disk.
2. Run fdisk inside that environment to:
   - Check that the CF had a primary partition.
   - Mark that partition as active if it wasn’t already.
3. Refresh the master boot record with:

   ```bash
   fdisk /mbr
   ```

   rewriting the boot code without touching the partition contents.
4. Then run:

   ```bash
   sys c:
   ```

   (or the appropriate drive letter for the CF) to copy core system files—io.sys, msdos.sys, command.com—in exactly the way DOS expects for a bootable disk.

The goal wasn’t to throw away the Fujitsu image; it was to blend:

- Keep the cloned data and install from the original drive.
- Layer on a bootloader and system stubs that this particular BIOS and DOS stack would recognize as “mine.”

It wasn’t glamorous. Different attempts produced different failure modes. But slowly, across the 4 GB and then the 16 GB card, the error changed character:

- From outright “invalid system disk.”
- To “okay, I’ll try to boot, but Windows is not happy with what it finds.”

That shift mattered.

### From “won’t boot at all” to “boots, but is wounded”

Eventually, the TLA 714 reached a new stage:

- The BIOS would hand off to the CF card without protesting.
- DOS/Win9x would start up from the CF-based install.
- I could see Windows making a real attempt to launch, even if it wasn’t pretty.

In other words, the CF stopped being “just a cloned image that refuses to boot” and became “a sort-of-migrated system with some broken bones.”
And once I was living in that world, the question naturally changed from:

“How do I make this card boot at all?”

to:

“What exactly is different enough from the original Fujitsu that Windows and the Tektronix software are acting confused?”

That’s where the file-level tools, especially `xcopy`, came in—first as a way to patch up the install, and later as the cause of a whole new class of problems.
Which brings us to the next act.


## Act IV – When `xcopy` Helped and Hurt

By the time I reached for `xcopy`, I’d already spent a lot of time just convincing the TLA 714 that a CompactFlash card could be a real boot drive:

- The failing Fujitsu had been imaged.
- That image had been written to CF (first onto an old 4 GB “camera card,” then onto a new 16 GB card).
- `fdisk`, `fdisk /mbr`, and `sys c:` had all taken turns making the CF “officially” bootable.
- The BIOS had finally stopped shouting “Invalid system disk.”


That moved me into a new phase: the system would boot, but Windows and the Tektronix software were clearly not okay.
This is where `xcopy` entered the story—first as a tool that helped me get further, and then as the quiet cause of a whole new class of problems.

### Booting from CF… into a crooked Windows

Once the CF card could boot, the TLA 714 finally pushed far enough to show more than BIOS errors. I started seeing:

- Windows 9x/embedded actually starting up.
- The Tektronix application trying to load, but not consistently.
- Complaints that smelled like missing or corrupted support files:
  - Missing .INF files (for example, APPS.INF errors).
  - Hardware wizard behavior that didn’t match what I’d seen on the original disk.


Nothing screamed “total disaster,” but it felt like a migrated install with broken bones:

- Some components clearly present.
- Others apparently missing, even though the clone should have preserved them.
- The system behaving differently than the Fujitsu did in its better moments.


Given all the sector-level work and bootloader surgery, the most likely culprit now was file-level: the way files had been shuffled between drives and environments.
That’s what pushed me toward DOS/Win98 tools and, specifically, `xcopy`.

### The VirtualBox / DOS phase: using `xcopy` to patch the system

To get a more “native” view of the Windows install than macOS could provide, I brought in a Windows 98 / DOS environment inside VirtualBox. The idea:

- Attach the CF card to the VM as a secondary disk (D: or similar).
- Mount either the Fujitsu image or a copy of its contents as another drive (C: or E:).
- Use `xcopy` from inside that environment to move critical directories over.


Typical commands looked like:

```bat
xcopy E:\WINDOWS\INF\*.* D:\WINDOWS\INF\ /e /h /c /y
```

or:

```bat
xcopy E:\PROGRA~1\*.* D:\PROGRA~1\ /e /h /c /y
```

with flags chosen to be “thorough”:

- /e – include all subdirectories, even empty ones.
- /h – include hidden and system files.
- /c – continue on errors.
- /y – don’t prompt before overwriting.


The intent was solid:

- Populate the CF-based install with known-good copies of key directories from the original image.
- Make sure hidden INF files and driver bits weren’t accidentally skipped.
- Avoid having to reinstall the Tektronix application from scratch.


In practice, it did get me further:

- More of Windows loaded cleanly.
- Some earlier complaints quieted down.
- The overall system started to resemble the original TLA environment more closely.


But there was a catch.

### DOS `xcopy` and the 8.3 name trap
DOS-era `xcopy` lives in a world of 8.3 filenames:
Long filenames like Program Files and Application Data get internal names like PROGRA~1 and APPLIC~1.
Windows 9x maintains both long and short names and expects them to stay in sync.

When you use `xcopy` in that environment, it can preserve long filenames—but only under the right conditions. If anything about the source/destination setup, FAT metadata, or intermediate steps is off, `xcopy` can quietly:

- Truncate long names.
- Rebuild short names that don’t match the original mapping.
- Split what used to be one coherent directory into two “versions” of itself from the OS’s perspective.


On the CF-based system, this started to show up as weird duplicates. For example:

`C:\Program Files`

and `C:\PROGRA~1`

coexisting in ways that didn’t quite mirror the original drive.
Short names and long names coexisting isn’t unusual by itself. The problem here was that after all the copying and cloning, they no longer lined up exactly the way the original install expected:

- Some paths and shortcuts resolved through `C:\Program Files\...`.
- Others resolved through `C:\PROGRA~1\...`.
- A few seemed to land in a half-baked directory structure that didn’t match either cleanly.


The Tektronix software and parts of Windows really cared about those exact paths. When they didn’t line up, I saw:

- Errors about missing INF files (APPS.INF and others).
- Add New Hardware behaviors that didn’t match the original system.
- General “wounded” behavior: components that looked installed, but refused to act like it.


`xcopy` had successfully moved bytes, but it had not preserved the exact long/short name relationships and directory layout that the TLA software depended on.

### On the TLA: symptoms of a subtly broken install

Back on the actual instrument, the consequences were:

- The system would boot into Windows.
- The Tektronix UI would partially load… sometimes.
- Device detection and driver installs felt confused.
- Specific INF files were reported as missing even though they existed in some form somewhere on disk.


It felt like the filesystem itself had a mild identity crisis: the map no longer matched the territory.
I had reached the limits of what DOS-era tools were going to fix gracefully. I now had:

- A bootable CF.
- A mostly complete file set.
- A Windows install that behaved differently from the original in ways I couldn’t fully trust.

What I needed next was a way to re-impose the original directory and filename structure from a higher vantage point—something that could see both the Fujitsu image and the CF card and treat long filenames as first-class citizens.
That’s when I went back to macOS.

### macOS as the “long filename repair shop” (and the Duh Moment)

Because I still had:

- The Fujitsu image (fujitsu_backup.img), and
- The CF card available via USB,

I could:

- Mount the Fujitsu image on macOS, exposing its filesystem as a volume.
- Mount the CF card as another volume.

My first instinct was to stay “pure” and do everything from the command line:

```bash
cp -R /Volumes/FUJITSU/Program\ Files /Volumes/CF_BOOT/
cp -R /Volumes/FUJITSU/WINDOWS/INF /Volumes/CF_BOOT/WINDOWS/
```

That works, and it keeps everything explicit. But after a lot of back-and-forth with AI about `dd`, geometry, and `xcopy` flags, I had a very simple realization:
I could just… use Finder.

- Drag a folder from the mounted Fujitsu image to the mounted CF card.
- Use Finder’s search to locate specific INF files.
- Visually confirm that directory structures matched.

Earlier in the process, I’d been (rightly) warned about letting modern tools “help” too much—things like automatic conversions, metadata, and attempts to “fix” old filesystems. Those warnings still matter in lots of contexts.
But in this specific case:

- I wasn’t touching the raw device anymore—just the filesystem.
- Both volumes were FAT-based, not APFS/HFS with exotic metadata.
- What I needed most was a faithful copy of filenames and directory shapes, not POSIX permissions.


So for once, the GUI was actually the safer and faster tool:

- Drag Program Files from the Fujitsu image to the CF.
- Drag WINDOWS\INF and other suspect trees the same way.
- Let macOS handle long filenames without ever thinking in 8.3.


Finder became the “duh” solution I’d overlooked while overthinking everything else. The honest truth is:
The breakthrough wasn’t a clever command.
It was remembering that I didn’t have to use one.
Once those key directories were refreshed from the original image—whether by Finder or cp -R—the duplicate / mismatched PROGRA~1 vs Program Files behavior settled down. The CF-based install started behaving much more like the original, and the remaining problems moved firmly into the driver / INF layer.

### Handing off to Act V: From file problems to driver problems

After the macOS repair pass:

- Boot reliability improved.
- Fewer file-level errors appeared.
- Most of the Windows environment and Tektronix software behaved like they belonged together again.


What didn’t improve was the front panel. It still wasn’t responding.
At that point, the question had changed again:

Not “Can this thing boot?”
Not “Are the files in the right place?”
But: “What drivers and INF files are missing or mis-installed that keep the front panel and other hardware from talking to Windows?”

That’s where Act V picks up:

- The Device Manager ghosts and yellow exclamation marks.
- INF files that existed but didn’t “exist” as far as Windows was concerned.
- The stubborn ADG343 driver and friends.
- And the moment the front panel finally woke up, turning a slow, smoky resurrection into a working logic analyzer ready for its second life.


## Act V – “Front Panel Not Responding”: The Driver That Woke It Up

By this point, the TLA 714 had survived a lot:

- A fire.
- A failing Fujitsu drive.
- Sector-level cloning drama.
- A geometry and bootloader identity crisis.
- `xcopy` quietly mangling long filenames.
- A careful repair pass from macOS.


The CompactFlash card now booted cleanly. Windows started reliably. The Tektronix environment looked, on the surface, like its old self.
Except for one very important thing:
The front panel wasn’t responding.
No button presses, no cursor movement, no sense that the row of soft keys and controls under the screen were anything more than decoration. The analyzer felt like a headless PC taped to a scope chassis.
After everything the instrument had been through (including smoke and heat), the obvious fear was:
“Did the fire or age actually kill the front panel hardware, and I’ve just spent all this time saving a brain with no body?”
It turned out to be something much more Windows-shaped.

### Device Manager: ghosts and yellow exclamation marks
The first clue lived where so many weird Windows problems live: Device Manager.
Opening it up (inside the TLA’s Windows session), I saw what you’d expect from a slightly scrambled embedded system:

- A few devices happily installed.
- A handful of “Unknown device” entries.
- Some items with yellow exclamation marks, complaining about missing drivers.


None of this is surprising after a clone + bootloader + file-level surgery. What mattered was which devices were unhappy.
Some were easy to recognize:

- A network card here.
- Maybe a USB controller or generic system device there.


But there were also entries that looked more mysterious—devices with cryptic names or generic labels that didn’t immediately scream “front panel,” but clearly mapped to Tektronix-specific hardware.
The pattern that emerged was:

- Windows was running.
- The Tektronix application could launch.
- But at least one critical hardware device—very likely the one that speaks for the front panel—didn’t have a working driver.

### The INF files that existed but didn’t “exist”
Earlier, during the clone and `xcopy` phase, I’d seen Windows complain about missing .INF files like APPS.INF. By now, many of those file-level problems were fixed by copying fresh structures from the Fujitsu image via macOS.
But Device Manager still didn’t want to play ball when I tried to update drivers the “normal” way:

- Right-click unknown device → Update Driver...
- Let Windows “search automatically” for a better driver.


Over and over, it would either:

- Fail to find anything, or
- Insist the best driver was already installed, despite the device clearly not working.


Digging through the filesystem, it was obvious that driver files and INFs were present somewhere:

- Tektronix-branded directories under C:\Program Files or similar.
- An install or Drivers directory on the cloned system.
- INF and SYS files with names that matched Tek hardware.


The problem wasn’t that the drivers weren’t there.
The problem was that Windows didn’t know where to look anymore.
Between the:

- Sector-level cloning.
- `xcopy` passes.
- Manual directory repairs.


…the usual assumptions Windows makes about where drivers live and how they’re registered had been disturbed. Some driver INF files were in staging folders Tektronix had used, others were hidden or system-flagged, and not all of them lived under C:\WINDOWS\INF where the hardware wizard prefers to graze.
From Device Manager’s perspective, those drivers might as well have been on Mars.

### Hunting the right INF: ADG343 and friends
The turning point in this whole mess centered on a specific INF: ADG343.
In a pile of Tektronix-related driver files, that INF (and related files) stood out as being tied to one of the internal devices the TLA uses to talk to its hardware. Whether “ADG343” maps to a particular chip, internal bus interface, or just Tek’s naming scheme, the important part for this story is:

- It was a real Windows driver INF.
- It was present on disk, but
- It was not somewhere Windows was automatically searching.


The fix ended up looking like old-school Windows driver work:

1. Locate the driver set.
2. Find ADG343.INF and its associated .SYS / .DLL files in the Tektronix install tree or a driver bundle copied from the original image.
3. Make sure they’re together in a single directory you control (for example, C:\TLA_DRIVERS\ADG343\).
4. Make it “visible” to the installer.
   - If they were hidden/system, clear those attributes so the file picker would actually show them.
   - Optionally copy ADG343.INF into C:\WINDOWS\INF as well, which is where Windows instinctively looks.
5. Use Device Manager’s “Have Disk” path.
   - Right-click the suspicious device in Device Manager (one of the unknowns or flagged entries that looked Tek-specific).
   - Choose Update Driver → Browse my computer for driver software → Let me pick from a list → Have Disk...
   - Point it directly at the folder containing ADG343.INF.


Once I did that, the behavior changed:

- Device Manager no longer shrugged; it recognized that the INF applied.
- It installed the driver, associated it with the previously-unknown hardware, and the yellow exclamation mark disappeared.


There were likely one or two additional small drivers that needed the same treatment—other Tektronix INF files that had been marooned by the cloning process. But ADG343 was the star of the show: the one that finally bridged the gap between Windows and a critical chunk of TLA hardware.

### The moment the front panel woke up
The payoff didn’t come instantly. This is still Windows, after all.
After installing the crucial drivers, I rebooted the TLA 714, half-expecting nothing to change. The system went through its usual motions:

- BIOS screen.
- Boot from CF (no more “invalid system disk” drama).
- Windows startup.


Then, at the point where I’d grown used to seeing a dead slab of buttons under the display, something different happened:

- The front panel LEDs flickered in that unmistakable “driver just loaded” way.
- Soft keys started to respond.
- Controls that had been inert for this entire adventure suddenly felt live.


The Tektronix application came up, and this time, the instrument felt like an integrated whole again:

- Screen, OS, and application aligned.
- Front panel and internal hardware talking.
- No obvious “I’m missing my body” behavior.


All the earlier work—the imaging with `dd`, the `fdisk /mbr` dance, the CF adapter surgery, the `xcopy` detour and macOS rescue—had been necessary but not sufficient. The final piece was deceptively small:
Make sure the right INF files are not just on disk, but actually being seen and used by Windows.
In this case, that meant finding ADG343 and its companions, putting them somewhere Device Manager could understand, and explicitly telling Windows, “Use this driver for that device.”
Once I did, a fire-survivor logic analyzer with a failing hard drive and a dead-seeming face became a working instrument again.


## Epilogue – A Survivor With Work To Do

When I first picked up the TLA 714 from the maker space bone yard, it was basically a question mark with a handle.
It had survived a fire that wiped out a lot of what we took for granted. The probes were gone. Bench space was at a premium as new gear came in during the rebuild. Nobody was sure if this big Tektronix box was still a logic analyzer or just a very heavy, very specific PC with a nice screen.
On top of that, I’m not a seasoned logic analyzer person. I wanted the 714 because I have a backlog of old machines that need better visibility, and I wanted to learn how to see what they’re doing at the signal level. The TLA was a promise: if I could bring it back, it would become the tool that helps save everything else.

What it needed turned out to be a strange mix of:

- Old-school disk imaging and bootloader surgery.
- CF adapter hardware hacking.
- DOS/Win98 muscle memory.
- Modern macOS tooling for long filenames.
- Windows INF spelunking.
- And a third presence: an AI context partner helping keep track of the plan.

Piece by piece, the puzzle shifted:

- From “it won’t boot at all.”
- To “it boots, but the clone isn’t trusted.”
- To “it boots, but the filesystem is weird.”
- To “it boots, but the front panel is dead.”
- To finally: “it boots, the filesystem is sane, the drivers load, and the front panel is alive.”


It’s easy, at the end, to only see the last step—the moment the front panel LEDs flicker and the buttons start responding again. But all the slow work underneath matters just as much: the disciplined imaging, the cautious `dd`, the `fdisk /mbr` and `sys c:`, the painful realization that `xcopy` had quietly sabotaged long filenames, the “duh” moment of just using Finder to drag folders, and the stubborn hunt for the right INF (like ADG343) that finally let Windows talk to Tektronix hardware again.

Now the TLA 714 sits in a very different context:

- It’s no longer a fire-scarred question mark on a shelf.
- It’s a working logic analyzer on a bench that’s being rebuilt.
- It’s a tool I can grow into as I start actually probing that backlog of older machines.
- And it’s also a record of a particular kind of collaboration:
  - Human hands and ears watching how a failing drive sounds and how a plastic header cracks.
  - An AI context partner holding the larger map: commands, options, boot strategies, and later, the structure of this very write-up.


If there’s any real lesson here, it’s probably this:

- Don’t assume “dead” just because something is in the bone yard.
- Don’t trust `xcopy` with your long filenames.
- Don’t be afraid to do careful, one-shot `dd` imaging—but know when a tool like `ddrescue` would be kinder.
- Don’t forget that a GUI file copy can be the right tool when you’re just trying to preserve names and shapes.
- And if you bring AI into the process, let it propose the map, but let your own sense of risk, sound, and smell decide how to walk it.


The TLA 714 is back.
I still don’t know everything it can do.
But now I get to find out—with a working front panel, a solid-state drive, and a story burned into it (and into me) that goes way beyond “I swapped a disk.”


## Appendix A – Imaging & Cloning the Fujitsu MHD2032AT

This appendix is the nuts-and-bolts log of how I backed up the original Fujitsu MHD2032AT and moved its contents onto CompactFlash using macOS.
The goal was:

- Make a byte-for-byte image of the failing drive exactly once.
- Do all experiments on CF cards and images, not the original drive.
- Keep the commands explicit enough that future-me (or someone else) can repeat the process without rereading the whole story.

I did this on macOS; the same ideas apply elsewhere, but the exact commands will differ.

### A.1 Hardware Setup

What I used:

- The original Fujitsu MHD2032AT 2.5" 44-pin IDE drive (from the TLA 714).
- A 44-pin IDE → USB adapter with its own power (or powered from USB).
- macOS machine with Terminal.

Basic hook-up:

- Remove the Fujitsu drive from the TLA 714.
- Plug it into the 44-pin adapter.
- Plug the adapter into the Mac.

macOS will usually pop up a “this disk is unreadable” dialog. That’s fine — we’re not asking macOS to understand the filesystem, just to expose the block device so we can image it.

### A.2 Identify the Drive on macOS

In Terminal:

```bash
diskutil list
```

Look through the output for a disk that:

- Matches the Fujitsu’s size (~3.2 GB).
- Is listed as external.
- Has no APFS/HFS volumes with friendly names (or shows up as “EFI” / “DOS_FAT_16” style).

You’ll see something like:

`/dev/disk2` (the whole disk)

`/dev/disk2s1` (a partition)

We care about the whole disk: /dev/disk2 in this example.
For the rest of this appendix, I’ll call that /dev/diskX.
On your system, replace X with the actual number.

### A.3 Unmount the Disk (But Don’t Eject It)

Before imaging, unmount any volumes so macOS doesn’t poke it:

```bash
diskutil unmountDisk /dev/diskX
```

This tells macOS “don’t try to mount filesystems from this disk,” but keeps /dev/diskX available for dd.
If you see something like “Unmount of all volumes on diskX was successful,” you’re good.

### A.4 Create the “Gold Master” Image with `dd`

Now we take a raw, sector-level snapshot of the entire Fujitsu drive.
In Terminal:

```bash
sudo dd if=/dev/rdiskX of=~/Desktop/fujitsu_backup.img bs=1m
```

Notes:

- `rdiskX` (with the r) is the raw device, which is faster for large sequential reads.
- `of=~/Desktop/fujitsu_backup.img` puts the image on your Desktop; change path if you like.
- `bs=1m` gives a 1 MB block size, a nice balance of speed and overhead.

This will run with no progress bar by default. When it finishes, you’ll see something like:

```
XXXX+0 records in
XXXX+0 records out
YYYYYYYY bytes transferred in Z.ZZZ secs
```

Where YYYYYYYY is roughly the size of the drive (a bit over 3 GB in this case).
At this point:

- fujitsu_backup.img is your gold master.
- The original Fujitsu drive can be treated as “archive only” from here on.

### A.5 Sanity-Check the Image

Before trusting the image, do a quick reality check.

Option 1: Inspect the partition table

```bash
fdisk ~/Desktop/fujitsu_backup.img
```

You should see:

- At least one partition entry.
- A sensible size.
- And (usually) the 0xAA55 signature in the last line of the table.

You don’t have to be a partition wizard — you just want to verify it looks like a real disk layout, not all zeros or noise.

Option 2: Attach it as a virtual disk

You can also have macOS attach it:

```bash
hdiutil attach -imagekey diskimage-class=CRawDiskImage ~/Desktop/fujitsu_backup.img
diskutil list
```

You should see a new /dev/diskY appear, with partitions that line up roughly with what you expect (a single FAT partition in many Win9x/Tektronix cases).

When done:

```bash
hdiutil detach /dev/diskY
```

If those checks look sane, the image is good enough to move on.

### A.6 Writing the Image to CompactFlash

I went through this step twice:

- Once with an old 4 GB CF card (recycled from a camera) as a test bed.
- Later with a new 16 GB CF card as the “real” target.

The flow is the same for both.
Plug the CF card into the same USB adapter and connect to the Mac.

Find it:

```bash
diskutil list
```

Identify the CF as /dev/diskY by size (4 GB, then 16 GB).

Unmount it:

```bash
diskutil unmountDisk /dev/diskY
```

Write the image:

```bash
sudo dd if=~/Desktop/fujitsu_backup.img of=/dev/rdiskY bs=64k conv=sync,notrunc
```

Why this command:

- `bs=64k` – smaller block size than the original read; a bit friendlier for writes and error handling.
- `conv=sync,notrunc` – pads short reads and prevents truncating the output, which helps avoid the “I wrote an image but it’s misaligned” problem.

Failure mode note:

At one point, with a bad `dd` invocation, I ended up with a CF card that, when mounted, showed a single 5 MB file named y instead of a normal directory tree. That’s a classic sign that the image write was misaligned or truncated.
The refined command above fixed that — once it completed cleanly, the CF’s filesystem looked like a real copy of the Fujitsu when mounted on macOS.

When the write completes:

```bash
diskutil eject /dev/diskY
```

Now you have:

- A gold master image (fujitsu_backup.img) safe on your Mac.
- A CF card that is a sector-level clone of the Fujitsu, ready for the next stage (bootloader fixes, DOS/Win98 tools, etc.).

### A.7 Summary & What I’d Do Next Time

What I actually did:

- Used `dd` to take a single, careful image from the failing drive.
- Used `dd` again to write that image to test CF (4 GB) and then final CF (16 GB).
- Fixed an early misaligned write (the infamous y file) with a better `dd` command.
- Treated the original Fujitsu as “read-only archive” once the image existed.

What I might do differently in a more fragile case:

- Use GNU `ddrescue` instead of `dd` for the first image, especially if the drive is flakier than this one was.
- Let `ddrescue` handle retries and keep a log, so a failed run can be resumed without re-stressing good sectors.
- Still do the second stage (writing to CF) with a straightforward `dd` once the good image exists.

But for this project, the combination of:

- One careful `dd` read.
- One careful `dd` write (with `bs=64k conv=sync,notrunc`).
- And then doing all further risk-taking on CF and images.

was enough to give me a solid base to work from.

## Appendix B – Making the CF Bootable (FDISK, `/MBR`, and `SYS`)

Once the Fujitsu drive was imaged and the image was written onto CompactFlash, the next hurdle was getting the CF card to behave like a real boot drive in the TLA 714.
This appendix focuses on the DOS/Windows 98 side of that process:

- Using FDISK to check and set the active partition.
- Using `fdisk /mbr` to repair the master boot record.
- Using `sys` to lay down the core system files (`io.sys`, `msdos.sys`, `command.com`) in the way DOS expects.
- Doing all of this from a DOS/Win9x environment (in my case, via a VM).

The exact sequence in real life involved a lot of iteration and a couple of dead ends. What I’m capturing here is the stable pattern that eventually worked.

### B.1 Goal & Context

Goal: Take a CF card that already has a sector-level clone of the Fujitsu (from Appendix A), and make the TLA’s BIOS and DOS/Windows accept it as a bootable C: drive.

Key constraints:

- The CF contents started as a straight clone of a ~3.2 GB Fujitsu image.
- The CF devices (4 GB test card and 16 GB final card) reported different geometry and were flagged as removable media.
- The TLA’s BIOS was picky: it recognized the CF as a device but often refused to treat it as a valid system disk until the bootloader and partition flags were just right.

### B.2 Getting the CF into a DOS/Win98 Environment

You need some environment where FDISK and SYS exist and can see the CF as a disk:

- A real Windows 98 / DOS machine with an IDE adapter, or
- A VirtualBox (or similar) VM running Windows 98 / DOS with the CF attached.

In my case, the pattern was:

- Run a Windows 98 SE (or DOS) VM in VirtualBox.
- Attach the CF card to the VM:
  - Either by passing it through as a USB device, or
  - Using a raw disk mapping (VirtualBox VMDK pointing at the CF device on the host).

The result inside the VM: the CF appears as a drive, usually D: or E:, while the VM’s own virtual hard drive keeps C:.

⚠️ Caution:

When using raw disks in a VM, triple-check which drive is which. You do not want to run `fdisk /mbr` on the VM’s own boot drive by accident.

### B.3 Inspecting the CF Partition with FDISK

Boot into DOS/Win98 in the VM and open a command prompt. Run:

```bat
fdisk
```

FDISK will by default talk about “Drive 1” (usually the VM’s own C:). You want to:

- Change to the disk corresponding to the CF (often “Drive 2”) if offered the choice.
- View partition information.

What you’re looking for on the CF:

- A Primary DOS Partition present.
- That partition marked as Active.
- A size that roughly matches the cloned Fujitsu data (e.g., ~3.2 GB even if the CF is larger).

If no partition is listed, or if nothing is marked Active, you have a couple of options:

Option A – Preserve the cloned layout (preferred if it already exists)

If the partition table from the Fujitsu clone appears intact but not marked Active:

- Use FDISK to Set Active Partition on the CF’s primary partition.
- Do not delete/recreate the partition unless you’re okay re-copying data from the image later.

Option B – Rebuild the partition (more destructive, but sometimes necessary)

If the partition table looks broken or missing:

- Use FDISK on the CF to:
  - Delete any nonsense partitions.
  - Create a new Primary DOS Partition using the full usable capacity (or at least the size you care about).
  - Mark it Active.
- After that, you may need to re-copy contents from the Fujitsu image to the CF (sector-level or directory-level, depending on your route).

In practice, I leaned toward Option A when possible to preserve the cloned data and only used FDISK to fix the Active flag and MBR code.

### B.4 Refreshing the Master Boot Record: `fdisk /mbr`

Even with a valid partition and the Active bit set, the boot code in the MBR can still be wrong, especially after cloning to a device with different geometry or “removable vs fixed” semantics.
DOS/Win9x gives you a blunt but effective tool for this.
From a DOS prompt in the VM (with the CF still attached):

```bat
fdisk /mbr
```

By default, this rewrites the master boot record code on the first disk FDISK sees. If you have multiple disks, make sure the CF is the one you’re targeting. Depending on environment, you may need to ensure the CF is treated as the current “drive 1” for this call.

What `fdisk /mbr` does:

- Replaces the bootstrap code in the MBR with a fresh copy.
- Leaves the existing partition table entries alone.
- Gives the BIOS a bootloader that matches what DOS/Win9x expects for a hard disk.

I ended up running `fdisk /mbr` on the CF at least once in the process, particularly after having cloned the image and wrestled with “invalid system disk” errors.

### B.5 Laying Down System Files: `sys`

Next, you want to be sure the CF has the essential system files in the exact way DOS expects. That’s what the `sys` command is for.
In the VM, once the CF’s partition is visible with a drive letter (say D:), run:

```bat
sys D:
```

(Replace D: with whatever the CF is, if different.)

What `sys` does:

- Copies `IO.SYS`, `MSDOS.SYS`, and `COMMAND.COM` from the running DOS/Win9x system onto the target drive.
- Makes sure they’re placed and flagged correctly so that drive is bootable from DOS’s point of view.
- Leaves the rest of the files and directories intact.

In the context of this project:

- The data and installed Tektronix software mostly arrived on the CF via sector-level cloning and later `xcopy` / Finder copies.
- `sys D:` was the stamp of legitimacy that told the BIOS and DOS: “Yes, this is a real system drive; you may boot from it.”

You can run `sys` multiple times without harm; it just reasserts that the system files are present and in charge.

### B.6 How You Know It’s Working (or Not)

After some combination of:

- `fdisk` (check/set Active)
- `fdisk /mbr` (refresh MBR code)
- `sys D:` (lay down system files),

you put the CF back into the TLA 714 and try to boot.

Broadly, I watched for these transitions:

Before fixes:

- TLA BIOS sees a primary master but says “Invalid system disk” or refuses to boot from it.

After FDISK /MBR / SYS (when things are improving):

- TLA BIOS hands off to the CF.
- You see DOS/Win9x boot messages starting.
- The system may still fail later (e.g., driver or file-level errors), but it’s at least clear it’s trying to boot from the CF as C:.

It took a few iterations before the TLA consistently treated the CF as a legitimate boot drive—but once it did, the errors moved up the stack to things we could fix at the filesystem and driver layers (Acts IV and V).

### B.7 Geometry, Removable Bits, and Why This Was Fussy

Part of why this stage was touchy is that:

- The original Fujitsu was a small, fixed 3.2 GB IDE drive with a particular geometry and “fixed disk” identity.
- The CF cards were newer flash devices, often:
  - Presenting fake CHS geometry mapped over LBA.
  - Advertising themselves as “removable” devices in their firmware.

So even though the bytes from the Fujitsu were copied onto the CF, the combination of:

different geometry

removable vs fixed semantics

and bootloader code tuned for the original drive

meant the BIOS needed extra convincing.

The trio of `fdisk` (Active partition), `fdisk /mbr` (fresh MBR code), and `sys` (system files laid properly) were the tools that eventually pushed it over the edge from:

“I see a disk, but I don’t trust it”

to:

“I see your CF as C:, and I’ll actually boot from it.”

Once that happened, the remaining problems (long filenames, `xcopy` quirks, and driver INF chaos) were easier to reason about because we were firmly in the OS layer instead of the bare metal boot layer.

## Appendix C – File-Level Repair & Long Filenames

This appendix covers the part of the journey where:

- The CF card booted.
- The partition and bootloader were good enough.
- But Windows and the Tektronix software were still acting… off.

The main tools here were:

- `xcopy` inside a DOS/Windows 98 environment (via VirtualBox), and
- A later, crucial repair pass using macOS (Finder + `cp -R`) to restore long filenames and directory structure from the original Fujitsu image.

The headline:

`xcopy` helped me patch the system,
but it also quietly broke long filenames in ways that only a modern filesystem could fix.

### C.1 Why File-Level Repair Was Needed

After the CF was:

- Cloned from the Fujitsu image,
- Made bootable with `fdisk /mbr` and `sys`,

…the TLA 714 could:

- Get through BIOS,
- Start DOS/Win9x from CF,
- Launch into Windows.

But once there, I saw:

- Complaints about missing INF files (e.g., APPS.INF).
- The Tektronix environment partially loading, then misbehaving.
- The Add New Hardware Wizard acting like the system was only half-installed.

This felt less like a “bad disk” problem and more like a crooked install:

- Files existed in some form, but
- Windows didn’t see the layout it expected.

The next step was to fix that layout.

### C.2 Using `xcopy` in a DOS/Win98 VM

To work more “natively” with the Windows install than macOS could, I used a Windows 98 / DOS VM in VirtualBox.

Setup:

- Attach the CF card to the VM (e.g., as D:).
- Mount a source volume that contained a good copy of the Fujitsu contents:
  - Either a virtual disk derived from fujitsu_backup.img, or
  - A copy of those directories on another VM-accessible disk (C: or E:).

From inside the VM, I had something like:

- E: – source (good Fujitsu-style file tree)
- D: – destination (CF-based install)

I used `xcopy` to copy specific directories from source → CF.

Examples:

Copy Windows INF directory:

```bat
xcopy E:\WINDOWS\INF\*.* D:\WINDOWS\INF\ /e /h /c /y
```

Copy Program Files (short-name based):

```bat
xcopy E:\PROGRA~1\*.* D:\PROGRA~1\ /e /h /c /y
```

Flags explained:

- /e – copy all subdirectories, including empty ones.
- /h – include hidden and system files.
- /c – continue on errors.
- /y – suppress “overwrite?” prompts.

What this achieved:

- Brought over missing or broken directories from the original install.
- Ensured hidden INF and system files weren’t skipped.
- Got the CF-based install closer to something Tektronix would recognize.

What it didn’t do well:

- Handle long filenames and their relationship to short 8.3 names with the precision the original install had.

### C.3 8.3 vs Long Filenames: What Broke

On Windows 9x systems, every file/directory can have:

- A long name (e.g., Program Files)
- A short 8.3 name (e.g., PROGRA~1)

The original Fujitsu install had a specific mapping between these, and the Tektronix software was written with certain assumptions about paths and names.
When using DOS-era `xcopy` in an environment that thinks in 8.3:

- Long names can be preserved, but
- If anything about the filesystem state is off, `xcopy` may:
  - Truncate long names.
  - Regenerate short names that don’t match the original.
  - Split what should be one logical directory into two partially overlapping views.

On the CF-based install, this manifested as:

- Seeing both C:\Program Files and C:\PROGRA~1, but
- Their contents and short-name relationships not matching exactly what lived on the Fujitsu.
- Some paths resolving to the wrong place or a partially populated directory.

Result: Windows and the Tektronix software effectively lived in a slightly different world than the one they were installed into originally. INF files could be present yet not found, shortcuts could point to subtly wrong paths, and features would fail in ways that looked like “missing files” even though the bytes were technically on disk.
This is what pushed me toward bringing macOS back into the loop—not for imaging, but as a long-filename-preserving file copier.

### C.4 macOS as a Long Filename Repair Shop

At this point I had:

- fujitsu_backup.img – a known-good image of the original drive
- A CF card that:
  - Booted,
  - Had a mostly correct directory tree, but
  - Showed signs of `xcopy`-induced naming weirdness

On macOS, I did:

Mount the Fujitsu image:

```bash
hdiutil attach -imagekey diskimage-class=CRawDiskImage ~/Desktop/fujitsu_backup.img
diskutil list
```

Let’s say it appears as /Volumes/FUJITSU.

Mount the CF card via USB:

```bash
diskutil list
# then
open /Volumes/CF_BOOT
```

(Assume /Volumes/CF_BOOT is the CF’s volume.)

Now I had two FAT volumes visible in Finder and Terminal:

- /Volumes/FUJITSU – original structure
- /Volumes/CF_BOOT – CF-based install

#### C.4.1 Command-line copy (initial approach)

My initial instinct was to stay in Terminal:

```bash
cp -R "/Volumes/FUJITSU/Program Files" "/Volumes/CF_BOOT/"
cp -R "/Volumes/FUJITSU/WINDOWS/INF" "/Volumes/CF_BOOT/WINDOWS/"
```

This works and keeps everything explicit. It’s nice for documentation, and it’s what you’d expect in a “serious” write-up.
But then I had the very human “duh” moment.

#### C.4.2 The Finder “Duh” Moment

At some point, after a long back-and-forth with AI about `dd`, geometry, `xcopy` flags, and INF paths, I realized:
I could just… drag the folders in Finder.

Because:

- I was no longer touching the raw device—just volumes already mounted by macOS.
- Both volumes were FAT-based, so I wasn’t dealing with APFS/HFS metadata or resource forks.
- My goal was simply to replicate names and directory shapes exactly.

Using Finder:

- Drag Program Files from /Volumes/FUJITSU to /Volumes/CF_BOOT.
- Drag WINDOWS/INF the same way.
- Use Finder’s search to find any specific INF or support folder I cared about and drag those too.

Under the hood, macOS was doing the right thing for this scenario:

- Preserving long filenames as they appear.
- Copying directory structure faithfully.
- Not trying to reinterpret everything through an 8.3 lens.

The net effect:

- C:\Program Files on the CF began to look and behave like C:\Program Files on the Fujitsu again.
- The short-name mappings (PROGRA~1, etc.) fell back into a sane shape relative to the long names.
- INF files and application paths that had been “almost right” became actually right.

Important caveats:

- This worked because I stayed at the filesystem level and both sides were FAT.
- I avoided any “Initialize disk?” dialogs and never let Disk Utility rewrite the partitioning.
- I did not use macOS to “fix” or “repair” the filesystem—only to copy files and folders.

### C.5 What This Fixed (And What It Didn’t)

After the macOS repair pass:

- Boot reliability improved.
- Fewer file-level errors appeared on the TLA.
- The Tektronix software behaved more like it did on the original drive.
- The recurring “missing APPS.INF” / mislocated INF weirdness largely cleared up.

What it did not fix:

- The front panel still didn’t respond, because that turned out to be a driver/INF registration issue inside Windows (Act V).
- Devices in Device Manager still showed as unknown or misconfigured until I manually pointed them at the right Tektronix INFs.

But without this file-level repair:

- Debugging driver issues would have been much harder, since some drivers and INFs would have stayed in structurally wrong places.
- I might have chased ghost problems caused purely by `xcopy` instead of the real missing-link drivers.

### C.6 If I Did This Again: File-Level Strategy

If I had to repeat this on another retro system:

Use `xcopy` sparingly, and treat it as a tool for:

- Small, well-understood directory copies.
- Simple cases where 8.3 behavior is fine.

For restoring large, complex trees like Program Files or WINDOWS\INF from a known-good image:

- Prefer a modern, long-filename-aware copy environment (macOS, Linux, or even later versions of Windows).
- Mount original image + target filesystem.
- Use GUI or `cp -R` / rsync-style tools to preserve filenames and directory shapes.

Always double-check:

- That the OS sees only one coherent Program Files tree.
- That INF and driver directories look the same on the clone as on the original image.

In this project, the combination of:

- `xcopy` (to initially patch things from within Win98/DOS), and
- macOS Finder / `cp` (to repair the long filename damage afterwards)

was what finally got the CF-based install to behave like a faithful copy instead of a weird cousin.

## Appendix D – Drivers, INF Files, and the Front Panel

This appendix is the practical “how-to” for the last mile:

- Getting from a bootable, mostly-correct CF install.
- To a fully functional TLA 714, including the front panel.

The main tools here are:

- Device Manager (inside the TLA’s Windows install).
- INF files from the Tektronix environment (notably ADG343.INF).
- The “Have Disk…” path in the Windows driver installer.

### D.1 Overview: What Was Actually Wrong

By the time I got to this stage:

- The TLA 714 booted reliably from CF.
- Windows and the Tektronix software largely behaved.
- Long filename issues had been repaired via macOS.

But the front panel was dead.

Symptoms:

- No response from front-panel buttons or soft keys.
- The Tektronix UI appeared, but the instrument felt like a “remote-only” PC.
- Device Manager showed some unknown or misconfigured devices.

Core issue:

Windows didn’t have the correct Tektronix device drivers properly registered, even though the driver files and INFs were present on disk.
The fix was mostly about finding, staging, and explicitly installing the right INF files—especially one called ADG343.INF.

### D.2 Inspecting Device Manager

Inside the TLA’s Windows session:

- Open Device Manager.
  - Usually via right-clicking My Computer → Properties → Device Manager, or similar depending on the OS flavor.
- Look for:
  - “Unknown device” entries.
  - Devices with yellow exclamation marks.
  - Anything with a Tektronix-ish or generic hardware name that might correspond to internal buses / panel controllers.

You’ll likely see a mix of:

- Standard PC hardware (IDE controllers, display, etc.) that are fine.
- A few devices that clearly failed to load a proper driver.

These unknown/misconfigured devices are your targets.

### D.3 Locating Tektronix Driver Files and INFs

On the CF-based Windows install, Tektronix drivers may live in places like:

- Under C:\Program Files\Tektronix\...
- Under a C:\TLA700 or C:\TLA-style directory
- In a dedicated Drivers or INF subfolder that shipped with the original install

From within Windows (or via macOS earlier in the process), identify:

- Any directories that look like driver bundles (folders with .INF, .SYS, .DLL files).
- Specifically locate ADG343.INF and its related files (.SYS, .VXD, .DLL, etc.).

You can:

- Use Windows’ Find / Search in Explorer to search for ADG343*.INF.
- Or, from a command prompt:

```bat
dir C:\ADG343*.INF /s
```

Once found, consolidate them into a known location, for example:

`C:\TLA_DRIVERS\ADG343\`

Make sure the INF and its associated .SYS/.DLL files live together.

Note:

In my case, the drivers were present on disk, but they weren’t in a place Windows automatically searched (like C:\WINDOWS\INF), and they hadn’t been properly associated with any device after the clone.

### D.4 Making INF Files “Visible” to Windows

Some Tektronix driver files may have:

- Hidden attributes
- System attributes
- Odd directory paths left over from the cloning process

To make them easier for the installer to see:

From a command prompt, clear hidden/system attributes if needed:

```bat
attrib -h -s C:\TLA_DRIVERS\ADG343\*.*
```

Optionally, copy the INF into C:\WINDOWS\INF:

```bat
copy C:\TLA_DRIVERS\ADG343\ADG343.INF C:\WINDOWS\INF\
```

This step is not strictly mandatory if you use the “Have Disk…” path and point directly at the driver folder, but it can help Windows recognize the INF as a legitimate driver candidate.

### D.5 Manually Installing the Driver with “Have Disk…”

For each suspicious device in Device Manager that you believe is Tektronix hardware:

- Right-click the device → choose Properties.
- Go to the Driver tab → click Update Driver…
- Select “Browse my computer for driver software” (or the equivalent phrasing).
- Choose “Let me pick from a list of drivers” → then click “Have Disk…”.
- In the file dialog, browse to the folder where ADG343.INF (or the relevant INF) lives:

  `C:\TLA_DRIVERS\ADG343\`

- Confirm the driver:
  - Windows should now see ADG343 as a valid driver for some device in that category.
  - Select it and continue.

If all goes well:

- Device Manager will replace the generic/unknown device with a specific Tektronix-flavored device entry.
- The yellow exclamation mark should disappear.
- If this device maps to part of the front panel or internal bus, this is one of the steps that unlocks it.

You may have to repeat this process for:

- Multiple unknown devices, each with its own INF.
- Additional Tektronix INF sets if the front panel or related subsystems are spread across several drivers.

### D.6 The Role of ADG343.INF

ADG343.INF was a keystone in my case:

- It corresponded to one of the internal Tektronix hardware interfaces—very likely tied to the front panel or a critical data path.
- It existed on disk but was orphaned: present, but never “seen” by Windows as a candidate for any device.

Once I:

- Gathered ADG343.INF and its related files into a known folder, and
- Used Device Manager’s “Have Disk…” to point at it,

Windows:

- Recognized the driver.
- Installed it.
- Bound it to the previously unknown/misconfigured hardware.

After a reboot, this was one of the key changes that let the front panel finally wake up and respond.

### D.7 Verifying Success

After installing the relevant INFs/drivers:

- Reboot the TLA 714.
- Watch for:
  - Front panel LEDs flickering during boot (a good sign that a panel or bus driver is loading).
  - Buttons and soft keys responding when the Tektronix UI appears.
- Open Device Manager again:
  - Confirm that the previously unknown/flagged devices:
    - Now show specific names, and
    - No longer have yellow exclamation marks.

If some devices are still unknown:

- Repeat the process with other Tektronix INF sets you discovered.

It’s entirely possible there are separate drivers for:

- The front panel
- Internal buses
- Specialized acquisition hardware

### D.8 Lessons Learned (Drivers & INF Layer)

From this last stage, a few durable takeaways:

- Cloning the disk doesn’t clone driver registrations.
  - Even if the bytes for .SYS and .INF are present, Windows may not rebind them correctly after a big migration.
- INF files must be both present and “visible.”
  - If they live in odd directories, are hidden, or never get pointed to via “Have Disk…”, Windows happily ignores them.
- Device Manager + “Have Disk…” is your friend.
  - Especially in retro / embedded systems, manually pointing Windows at the right INF can be the difference between mystery hardware and a working front panel.
- Keep an eye on Tektronix-specific INFs.
  - Names like ADG343 may not mean much by themselves, but they’re often the glue between the OS and the instrument’s personality.

In this project, the front panel coming back was less about some magical registry trick and more about:

- Finding the right INF,
- Putting it somewhere Windows could see,
- And saying, explicitly: “Use this for that device.”

Once that clicked, the TLA 714 finally behaved like a cohesive instrument again.

## Appendix E – Tools, AI, and How I’d Do It Next Time

This appendix is less “type this command” and more “remember how you want to think about these tools in the future”—especially AI.
It covers:

- How I used `dd` vs what `ddrescue` might have done better.
- How AI acted as a context partner, not just a search box.
- How I’d frame questions differently next time for safer, saner repairs.

### E.1 `dd` vs `ddrescue`: Imaging Tools and Risk

In this project, I used `dd` to:

- Take a one-shot image of the Fujitsu onto macOS.
- Write that image onto CF cards (4 GB test card, then 16 GB final).

That worked:

- The drive was weak but not totally catastrophic.
- One careful sequential pass was enough to get a valid image.
- Once the image existed, all dangerous experimentation moved to CF and image files, not the original drive.

However, if I run into a drive that feels worse than this one, I’ll probably want:

- GNU `ddrescue` as the first imaging tool for the failing disk, because it:
  - Keeps a logfile, so you can stop and resume without re-reading good sectors.
  - Skips over bad regions initially, then returns with smaller block sizes and limited retries.
  - Is designed specifically for data recovery from marginal media.

Short version for future me:

- Healthy-ish but old drive, low stakes → `dd` is acceptable if you’re careful.
- Truly failing, irreplaceable drive → start with `ddrescue` and treat `dd` as a lower-level write tool after you have a good image.

In this project, I basically did:

- ✅ Correct shape: one-shot `dd` → image → CF → stop touching the original disk.
- ⚠️ With hindsight: in a nastier case, I’d want `ddrescue` in the mix from the beginning.

### E.2 How AI Showed Up (and Didn’t)

Across this repair, AI (first Gemini, then ChatGPT/4o/5.1) wasn’t just a “what command do I type” oracle. It acted more like a:

- context partner that held onto the evolving plan while I poked at the hardware.

Things it did well:

- Structured the plan:
  - “First, get a sector-level backup.”
  - “Then make CF bootable.”
  - “Then worry about Windows and Tektronix software.”
- Gave concrete commands and options:
  - `diskutil list`, `dd` variants, `fdisk /mbr`, `sys c:`, `xcopy` flags.
- Helped name the layers of the problem:
  - BIOS/bootloader vs filesystem vs driver/INF vs physical hardware.

Things it couldn’t do:

- Hear the Fujitsu’s spin-up hesitation or feel when “one more try” felt like a bad idea.
- See the extra key pin on the right-angle header and know it had to go.
- Notice the tiny crack in the plastic when that pin popped free.
- Feel the difference between “I’m slightly nervous” and “I’m genuinely not okay risking this drive.”

Those embodied bits were on me.
So the effective pattern was:

- AI held the map, the options, the syntax, and the “what else could I try?” space.
- I held the risk budget and the “is this actually safe to attempt on this particular piece of hardware right now?” judgment.

### E.3 Better Questions to Ask AI Next Time

One of the subtle failure modes is that AI will happily give you a standard solution even when your situation isn’t standard.
Example:

- You say: “I have a failing old hard drive I need to clone.”
- It says: “Use `dd` with these parameters.”
- It may not automatically say: “Also, consider `ddrescue` if this is really fragile.”

So next time, I want my questions to bake in risk level and conservatism more explicitly.
Some prompts I’d reuse:

- “Treat this as a fragile, irreplaceable drive. What’s the gentlest viable imaging strategy?”
- “Compare `dd` vs `ddrescue` for this specific scenario. What do I gain/lose each way?”
- “Here’s exactly what I’ve already done. What are the failure modes I should watch for before I proceed?”
- “Propose a plan that minimizes the number of power cycles and full-pass reads on this disk.”

And later in the process:

- “Now that I have a booting but wounded system, what are the smallest, safest steps to move toward a clean install without nuking everything?”
- “Assume I want to preserve long filenames and existing application paths. Which tools should I avoid using?”

Basically: make AI speak to risk and tradeoffs, not just “steps.”

### E.4 Using Multiple Models as “Second Opinions”

In this story, you already did something smart: you had Gemini and ChatGPT both in the loop at different times.
That’s worth keeping as a pattern:

- Model A suggests a plan.
- Model B critiques or refines it.
- You reconcile based on:
  - What they agree on
  - What they disagree on
  - What your hardware and gut are telling you

For high-risk steps (like first imaging attempts on a dying disk), sanity-checking across two models is a good way to surface blind spots, especially where one is a bit too confident about a “stock solution.”

### E.5 “GUI Is Allowed” and Other Remembered Permissions

A theme in this project:

- Started overly CLI-centric (everything in Terminal, `cp`, etc.)
- Ended up remembering that Finder is allowed when I’m just copying FAT folders and filenames.

Same goes for:

- Using Device Manager and “Have Disk…” rather than trying to script driver installs.
- Leaning on visual confirmation (sections of the filesystem matching the original) instead of only trusting commands.

Future-me reminder:

It’s okay to pick the tool that’s clearer and safer, even if it’s less “hardcore.”
Sometimes that’s the command line.
Sometimes that’s drag-and-drop in a GUI.
Sometimes it’s Device Manager with a mouse click.

### E.6 How I’d Summarize AI’s Role to Someone Else

If I had to describe this process to another retro nerd wondering whether to bring AI into their repair, I’d say:

- Use AI as a planning partner, not as a button-pusher.
- Ask it to:
  - Lay out the phases (image, bootloader, filesystem, drivers)
  - Name multiple options for each phase (e.g., `dd` vs `ddrescue`)
  - Explain failure modes and how to detect them
- Don’t ask it to:
  - Override what you’re seeing/hearing/smelling from the hardware
  - Make the final call on “one more spin” vs “walk away”

And maybe this, which feels pretty close to what actually happened here:

Let AI propose how to move the electrons.
Let your senses decide how much of that plan your hardware can safely take.

For the TLA 714, that mix was enough:

- The tech stack: `dd`, CF adapters, FDISK, `sys`, `xcopy`, Finder, Device Manager.
- The AI stack: Gemini + ChatGPT as context partners.
- The human stack: actual hands on actual hardware, listening for when to push and when to stop.

All of that together is how a smoky, non-booting analyzer turned into a working tool with a story baked into every layer—from the boot sector to the front panel LEDs.

### E.7 Field Note – Dyad as Instrument

This whole repair is one small instance of a Flux-style dyad: two different pattern-makers (me + AI) co-attending to a very specific physical system. The important part for me isn’t that the AI gave good commands; it’s that we kept returning to the same field of attention together until the instrument woke up.
