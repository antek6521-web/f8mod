# Mod F8: tracers + obramówka graczy (Fabric 26.3)

Na GitHubie utwórz **puste** repozytorium (zaznacz "Add a README"). Dla każdego pliku: "Add file" → "Create new file", w nazwę wklej **całą ścieżkę**, w treść kod, potem "Commit changes". Plik z punktu 8 dodaj na końcu.

## 1. settings.gradle
```groovy
pluginManagement {
    repositories {
        maven { url = 'https://maven.fabricmc.net/' }
        mavenCentral()
        gradlePluginPortal()
    }
}
rootProject.name = 'f8mod'
```

## 2. build.gradle
```groovy
plugins {
    id 'net.fabricmc.fabric-loom' version '1.17-SNAPSHOT'
}

version = '1.0.0'
group = 'pl.f8mod'

dependencies {
    minecraft 'com.mojang:minecraft:26.3'
    implementation 'net.fabricmc:fabric-loader:0.20.1'
    implementation 'net.fabricmc.fabric-api:fabric-api:0.168.0+26.3'
}

tasks.withType(JavaCompile).configureEach {
    options.release = 25
}
```

## 3. gradle.properties
```properties
org.gradle.jvmargs=-Xmx2G
```

## 4. src/main/resources/fabric.mod.json
```json
{
  "schemaVersion": 1,
  "id": "f8mod",
  "version": "1.0.0",
  "name": "F8 Mod",
  "environment": "client",
  "entrypoints": { "client": ["pl.f8mod.F8Mod"] },
  "mixins": ["f8mod.mixins.json"],
  "depends": { "minecraft": "26.3", "fabric-api": "*" }
}
```

## 5. src/main/resources/f8mod.mixins.json
```json
{
  "required": true,
  "package": "pl.f8mod.mixin",
  "compatibilityLevel": "JAVA_25",
  "client": ["OutlineMixin"],
  "injectors": { "defaultRequire": 1 }
}
```

## 6. src/main/java/pl/f8mod/F8Mod.java
```java
package pl.f8mod;

import com.mojang.blaze3d.platform.InputConstants;
import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.fabricmc.fabric.api.client.keymapping.v1.KeyMappingHelper;
import net.fabricmc.fabric.api.client.rendering.v1.level.LevelRenderEvents;
import net.minecraft.client.KeyMapping;
import net.minecraft.client.Minecraft;
import net.minecraft.gizmos.Gizmos;
import net.minecraft.resources.Identifier;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.phys.Vec3;

public class F8Mod implements ClientModInitializer {
    public static boolean tracers = false;
    public static boolean outline = false;

    @Override
    public void onInitializeClient() {
        KeyMapping.Category category = KeyMapping.Category.register(
                Identifier.fromNamespaceAndPath("f8mod", "main"));
        KeyMapping key = KeyMappingHelper.registerKeyMapping(new KeyMapping(
                "Panel F8", InputConstants.Type.KEYBOARD, InputConstants.KEY_F8, category));

        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            while (key.consumeClick()) client.setScreenAndShow(new PanelScreen());
        });

        LevelRenderEvents.BEFORE_GIZMOS.register(context -> drawTracers());
    }

    private void drawTracers() {
        Minecraft client = Minecraft.getInstance();
        if (!tracers || client.level == null || client.player == null) return;

        float delta = client.getDeltaTracker().getGameTimeDeltaPartialTick(true);
        Vec3 start = client.player.getEyePosition(delta)
                .add(client.player.getViewVector(delta));

        for (Player p : client.level.players()) {
            if (p == client.player) continue;
            Vec3 end = p.getPosition(delta).add(0, p.getBbHeight() / 2, 0);
            Gizmos.line(start, end, 0xFFFF3C3C, 2f).setAlwaysOnTop();
        }
    }
}
```

## 7. src/main/java/pl/f8mod/PanelScreen.java
```java
package pl.f8mod;

import net.minecraft.client.gui.components.Button;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.network.chat.Component;

public class PanelScreen extends Screen {
    public PanelScreen() {
        super(Component.literal("Panel F8"));
    }

    @Override
    protected void init() {
        addRenderableWidget(Button.builder(label("Tracers", F8Mod.tracers), b -> {
            F8Mod.tracers = !F8Mod.tracers;
            b.setMessage(label("Tracers", F8Mod.tracers));
        }).bounds(width / 2 - 75, height / 2 - 24, 150, 20).build());

        addRenderableWidget(Button.builder(label("Obramówka", F8Mod.outline), b -> {
            F8Mod.outline = !F8Mod.outline;
            b.setMessage(label("Obramówka", F8Mod.outline));
        }).bounds(width / 2 - 75, height / 2 + 4, 150, 20).build());
    }

    private static Component label(String name, boolean on) {
        return Component.literal(name + ": " + (on ? "WŁ" : "WYŁ"));
    }

    @Override
    public boolean isPauseScreen() {
        return false;
    }
}
```

## 8. src/main/java/pl/f8mod/mixin/OutlineMixin.java
```java
package pl.f8mod.mixin;

import net.minecraft.client.Minecraft;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.entity.player.Player;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfoReturnable;
import pl.f8mod.F8Mod;

@Mixin(Minecraft.class)
public class OutlineMixin {
    @Inject(method = "shouldEntityAppearGlowing", at = @At("HEAD"), cancellable = true)
    private void f8mod$outline(Entity entity, CallbackInfoReturnable<Boolean> cir) {
        if (F8Mod.outline && entity instanceof Player) {
            cir.setReturnValue(true);
        }
    }
}
```

## 9. .github/workflows/build.yml
```yaml
name: build
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 25
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '9.6.0'
      - run: gradle build
      - uses: actions/upload-artifact@v4
        with:
          name: mod
          path: build/libs/*.jar
```

## Po dodaniu plików
Zakładka **Actions** → ostatni "build" z zielonym znaczkiem → **Artifacts** → "mod". Rozpakuj ZIP i wrzuć `f8mod-1.0.0.jar` do folderu `mods` razem z **Fabric API** (Minecraft 26.3 z Fabric Loaderem).
