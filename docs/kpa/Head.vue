<script setup lang="ts">
    const { version } = defineProps<{
        version: string;
    }>();

    // 3.0 起发布产物改用统一命名（kipphi-apparatus-desktop-<tauri|electron>-<版本>-<架构>-<平台>）
    const modernAsset = Number(version.split(".")[0]) >= 3;
</script>

<template>
    <ul style="border-radius: 5px; padding: 8px; padding-left: 32px; background-color: #6cf5;">
        <li>获得可执行程序：<a :href="'https://github.com/TeamZincs/kipphi-apparatus/releases/tag/app-v' + version">GitHub</a>
            <ul v-if="modernAsset">
                <li>Windows x86_64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-tauri-${version}-x86_64-windows.exe`">Tauri EXE Installer</a></li>
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-electron-${version}-x86_64-windows.exe`">Electron EXE Installer</a></li>
                    </ul>
                </li>
                <li>Linux x86_64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-tauri-${version}-x86_64-linux.AppImage`">Tauri AppImage</a></li>
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-electron-${version}-x86_64-linux.AppImage`">Electron AppImage</a></li>
                    </ul>
                </li>
                <li>Linux aarch64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-tauri-${version}-aarch64-linux.AppImage`">Tauri AppImage</a></li>
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-electron-${version}-arm64-linux.AppImage`">Electron AppImage</a></li>
                    </ul>
                </li>
                <li>MacOS x86_64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-tauri-${version}-x86_64-macos.dmg`">Tauri DMG</a></li>
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-electron-${version}-x86_64-macos.dmg`">Electron DMG</a></li>
                    </ul>
                </li>
                <li>MacOS aarch64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-tauri-${version}-aarch64-macos.dmg`">Tauri DMG</a></li>
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-desktop-electron-${version}-arm64-macos.dmg`">Electron DMG</a></li>
                    </ul>
                </li>
                <li>Android: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-mobile-tauri-${version}-aarch64-android.apk`">Tauri APK</a></li>
                    </ul>
                </li>
            </ul>
            <ul v-else>
                <li>Windows x86_64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus_${version}_x64-setup.exe`">Tauri EXE Installer</a></li>
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-electron-Setup-${version}.exe`">Electron EXE Installer</a></li>
                    </ul>
                </li>
                <li>Linux x86_64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus_${version}_amd64.AppImage`">Tauri AppImage</a></li>
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-electron-${version}.AppImage`">Electron AppImage</a></li>
                    </ul>
                </li>
                <li>Linux aarch64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus_${version}_aarch64.AppImage`">Tauri AppImage</a></li>
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-electron-${version}-arm64.AppImage`">Electron AppImage</a></li>
                    </ul>
                </li>
                <li>MacOS x86_64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-electron-${version}.dmg`">Electron DMG</a></li>
                    </ul>
                </li>
                <li>MacOS aarch64: 
                    <ul class="horizontal">
                        <li><a :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-apparatus-electron-${version}-arm64.dmg`">Electron DMG</a></li>
                    </ul>
                </li>
                <li>Android: 
                    <ul class="horizontal">
                        <li><a  :href="`https://github.com/TeamZincs/kipphi-apparatus/releases/download/app-v${version}/kipphi-mobile-${version}-android.apk`">Tauri APK</a></li>
                    </ul>
                </li>
            </ul>
        </li>
        <li>阅读 Wiki 文章：<a href="https://pgrfm.miraheze.org/wiki/Tutorial:奇谱发生器/从Re:PhiEdit迁移">Phigros 自制谱 Wiki</a></li>
        <li>加入官群：478824121</li>
    </ul>
</template>

<style>
.horizontal {
    display: inline-block;
}

.horizontal li {
    display: inline-block;
}

.horizontal li:not(:last-child) ::after {
    content: "·";
    margin: 0 8px;
    color: white
}
</style>