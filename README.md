# meowdiocre

<img align="right" width="190" alt="konata-as-yuki-nagato" src="https://github.com/user-attachments/assets/71b5106c-3e53-4c19-9d56-09f389e789a6" />

Windows 与 Linux 内核、Hypervisor 和各种底层机制。

<table>
  <tr>
    <td>
      <a href="https://www.youtube.com/watch?v=sWcLccMuCA8">
        <img src="https://thumb.wikimedia.org/wikipedia/en/thumb/8/82/Selected_Ambient_Works_85-92.png/250px-Selected_Ambient_Works_85-92.png" width="72" alt="Selected Ambient Works 85-92" />
      </a>
    </td>
    <td>
      <b><a href="https://www.youtube.com/watch?v=ToV6Ke0Q_ew">em2500 M253X</a></b><br />
    </td>
  </tr>
</table>

## 当前研究

- [JohnSmith](https://github.com/meowdiocre/JohnSmith) · 2026 · Windows x64 研究型 Hypervisor，包含 Intel VT-x/EPT 和 AMD SVM/NPT 后端。配套控制端见 [johnsmithctl](https://github.com/meowdiocre/johnsmithctl)。
- [vmw](https://github.com/meowdiocre/vmw) · 2026 · KVM/Windows 实验环境自动化工具，包含内核、QEMU 和固件补丁。基于 AutoVirt，目前已在 AMD 宿主机上测试。
- [HvD](https://github.com/meowdiocre/HvD) · 2026 · 用户态和内核态测量工具，用于研究 Windows 下的 Hypervisor 行为。
- 基于 Hypervisor 的 Rootkit · 2026 · 私有项目
- BootKit Hyper-V 劫持框架 · 2026 · 私有项目

这些都属于实验性质的项目，各仓库文档里说明了具体范围和已知限制。

## 工具与实验

- [UpdatedDriverPackScan](https://github.com/meowdiocre/UpdatedDriverPackScan) · 2026 · 用于扫描 Windows 驱动 PE 节区和签名状态的 Python 工具。
- [ss-overlay-hook](https://github.com/meowdiocre/ss-overlay-hook) · 2026 · 通过 SteelSeries 覆盖层窗口进行 Direct3D 11 / ImGui 渲染。
- [AntiAntiDebuggerExpert](https://github.com/meowdiocre/AntiAntiDebuggerExpert) · 2026，已归档 · x64dbg 插件，尝试用 Unicorn 模拟执行来处理反调试检测。
- [devirtz-kernel](https://github.com/meowdiocre/devirtz-kernel) · 2026 · Linux KVM/AMD SVM 研究快照，附带相对于原内核代码树的修改记录。

## 上游贡献

- [VMware PDB 符号解析](https://github.com/hzqst/VmwareHardenedLoader/pull/79) · 2026 年 8 月合入。
- [Hyprland 分屏模式兼容性修复](https://github.com/koeqaife/hyprland-material-you/pull/221) · 2026 年 3 月合入。
- [Waynergy 超时问题修复](https://github.com/r-c-f/waynergy/pull/118) · 2026 年 9 月合入。
