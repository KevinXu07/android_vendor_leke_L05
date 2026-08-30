# Vendor blobs — Leke Pad-L05 (leke/L05)

LineageOS 15.1 的 vendor 私有组件仓库，配合
[android_device_leke_L05](https://github.com/) 设备树使用。

## 内容

`proprietary/` 下的全部文件提取自 **Leke Pad-L05 原厂 Android 7.1.1
（msm8953_64-user 7.1.1 NMF26F，2022-05 构建，test-keys）的系统 dump**，
由 `device/leke/L05/extract-files.sh` 依照 `proprietary-files.txt` 自动生成布局，
生成规则遵循 LineageOS extract-utils 惯例。

对应文件清单见设备树仓库的 `proprietary-files.txt`；
`Android.mk` / `L05-vendor.mk` / `BoardConfigVendor.mk` 为 extract-utils 生成的
构建胶水（可用 `device/leke/L05/setup-makefiles.sh` 重新生成）。

## 法律说明

这些文件是高通 / Leke / Google 等版权方的**闭源专有软件**，本仓库仅为
便于该设备 LineageOS 移植与个人刷机而再分发，不含任何开源许可授权。
如你是版权方并要求下架，请提 issue 或联系仓库所有者。
（本仓库模式与 TheMuppets 系列 proprietary_vendor_* 仓库一致。）

## 无 vendor 分区说明

L05 的 GPT 没有 vendor 分区，`BoardConfig.mk` 设置了
`TARGET_COPY_OUT_VENDOR := system/vendor`，
因此本仓库的 blob 在成品 ROM 中位于 `system/vendor` 下。
