#######################################################################
#                         Anarchy Kernel                              #
#                       Official Changelog                            #
# +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++ #
#                    Main Source Contributors                         #
#  * Initial Kang & Cherry-Picks From: andrey080070@xdaforums.com *   #
#   + https://github.com/Andrey0800770/samsung_sdm845-kernel.git +    #
#                               &                                     #
#             *Many Kangs Provided By Alex Furina*                    #
#      + https://github.com/AlexFurina/kernel_samsung_sdm845 +        #
#                               &                                     #
#                      *Code Aurora Forums*                           #
#       + https://git.codelinaro.org/clo/la/kernel/msm-4.9 +          #
#                               &                                     #
#       *Main Project Developer: The~Skater~187@xdaforums.com*        #
#                + https://github.com/TheSkater187 +                  #
#                   + https://github.com/187MoD +                     # 
#                              \+/                                    #
#              *Compiled with LLVM-Project Toolchains*                #
#             @ https://github.com/llvm/llvm-project @                #
#                              \+/                                    #
#                         *MOLD LD Linker*                            #
#                @ https://github.com/rui314/mold @                   #
#######################################################################

# 
#######################################################################
##12/20/2026
# --v1.1
# 
* Test:New "MOLD" LD Linker Written In Rust~(rui314)
* Updated To & Compiled With LLVM-Project Toolchain 23.1.7
* Implemention Of "Incremental" Versioning System For Future Updates
* Update "GPU Workqueue Priority" For Smoother, Faster Graphic Rendering
* Nuked:Kperfmon,MPSD,Samsung tzic & tz_iccc Services~(Alex Furina)
* Kanged:"Samsung LMK Debug Driver" Ported From N770F~(Alex Furina)
* Adjust Memory Threshold For Better RAM Performance~(RamKernel)
* Kanged:[BACKPORT]"Sec_MM Port"~(Alex Furina & ananjaser1211)
* Allow Adreno To Use Lowest Frequency Possible @Idle~(Kholk)
* Optimization Of Slimbus Overclocking~(Synergy Kernel Team)
* Kanged:Samsung "Freecess" Ported From N770F~(Alex Furina)
* Optimized"Arm64"Memory Utilities~(franciscofranco)
* Kanged:[BACKPORT]"Crypto" From N770F~(Alex Furina)
* Enable:SCHED_CORE_ROTATE For Longer CPU Life Span
* Remove:Broke/Outdated "Interactive" CPU Governor
* Kanged:[BACKPORT]"Locking/RTMutex"~(Alex Furina)
* Disable:"KSU+SUSFS" (For Now?)[Signature Issues]
* Nuked:A Bunch Of Useless Firmware~(Alex Furina)
* Patch:"C.A.F."4.9 GPU Driver Patches~(11/26)
* Android Kernel Graphite Definition~(Ktoonsz)
* Remove:Broken "Interactive" CPU Governor
* "Spoofed Bootloader" Flags~(Alex Furina)
* Revert: Thermal Governors Set To Default
* Toggle "CRC Software" On/Off~(Andip71)
* Patch:"qseecom" Memory Issue~(C.A.F.)
* Enable:"Expiremental" Kernel Features
* Enabled: -O3 cortex-a53 Optimizations
* Disable:"Power Efficient Workqueues"
* Enable: "Arch Power" By Default
* Import:"Adreno Idler"~(Arter97)
* Import:"Powersuspend"~(Faux123)
* Import:"Quickwakeup"~(Faux123)
* Fixed Several Compiler Errors
* IPV4:Speed Tweaks~(RamKernel)
* More "Page_writeback" Tuning
* More "Drop_Cache" Tuning
# 
#######################################################################
## -11/16/2026
# --v.1.0   (-Initial Commit)
# 
* Compiled with LLVM-Project Toolchain 23.1.6: https://github.com/llvm/llvm-project
  ~~ -O3 cortex-a75 Optimizations
* CPU & DEV Frequency Min/Max Limits Removed~(KToonsz & Albinoman)
* Frandom Number Generator For Faster Entropy~(Eli Billaue)
* Disabled Gentle Fair Sleepers For Better Battery Life
* LZ4-Compressed Ramdisk For Added Performance
* Adjusted Write Back For More I/O Performance
* Set_USERSPACE_Thermal Governor As Default
* ASYNC Tweaks (For Better I/O Response)
* 257mhz GPU Underclock~(andrey080070)
* 845mhz GPU Overclock~(andrey080070)
* Bumped Up Stock Readahead To 512mb
* High Priority Workqueue~(KToonsz)
* Full "DroidSpaces" Kernel Support
* Kernel Level_VM_Adjustments
* Enabled Disabling "fsync"
* Kernel_NEON Enabled
* Slimbus Overclock
# 
###############################################################################
#                     ~Andrey Kernel Base~
#                 Initial Source Code Features
# 
* Upstream Kernel version 4.9.337 w/ Latest Andrey source commits~(June 2026)
* Upstreamed LZ4 to 1.10.0 with arm64 V8 ASM lz4 decompression acceleration
* Spoofed simple_gpu_algorithm by Andrey (use Andrey's SmartPack to enable)
* Fair Queuing net Scheduler (set as default)
* KCAL/KLAPSE (Advanced Color Control)
* BBR TCP algorithm (set as default)
* Latest fixes from lineage-msm-4.9
* Tweaks for better RAM management
* Android 16 and lower supported.
* Support of more CPU governors.
* Hide bootloader unlocked flags
* LZ4KD compressor from Huawei
* Simple maphide for lineageos
* exFAT working on AOSP/OneUI
* MTP working on AOSP/OneUI
* Upstreamed ZSTD to 1.5.7
* UFS Health info support
* Westwood tcp algorithm
* Anxiety I/O scheduler
* Wireguard support
* Vibration Control
* BFQ I/O scheduler
* Enabled OverlayFS
* Boeffla Wakelock
* Undervolt on GPU
* Optimized VDSO32
* EROFS Supported
* F2FS Supported
* BORE Scheduler
* NTFS Supported
* Updated SuSFS
* IncrementalFS
* Enabled Zram
* NFC Working
* KernelSU
# 
#######################################################################
# 187MoD~Creation @https://github.com/187MoD
