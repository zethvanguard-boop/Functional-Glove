# Arc Glove: all code in one file

Each section header is the file path. Create each file at that path.
Texture: see the last section (base64 image of your glove).

## src/main/java/com/arcglove/ArcGlove.java

```java
package com.arcglove;

import java.util.List;
import net.minecraft.ChatFormatting;
import net.minecraft.core.particles.ParticleTypes;
import net.minecraft.core.registries.Registries;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.network.chat.Component;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.sounds.SoundSource;
import net.minecraft.world.InteractionHand;
import net.minecraft.world.InteractionResultHolder;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.entity.projectile.ProjectileUtil;
import net.minecraft.world.item.CreativeModeTab;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;
import net.minecraft.world.item.TooltipFlag;
import net.minecraft.world.item.UseAnim;
import net.minecraft.world.level.ClipContext;
import net.minecraft.world.level.Level;
import net.minecraft.world.phys.AABB;
import net.minecraft.world.phys.EntityHitResult;
import net.minecraft.world.phys.HitResult;
import net.minecraft.world.phys.Vec3;
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;
import net.minecraftforge.registries.DeferredRegister;
import net.minecraftforge.registries.ForgeRegistries;
import net.minecraftforge.registries.RegistryObject;
import org.jetbrains.annotations.Nullable;

@Mod(ArcGlove.MODID)
public class ArcGlove {
    public static final String MODID = "arcglove";

    public static final DeferredRegister<Item> ITEMS =
            DeferredRegister.create(ForgeRegistries.ITEMS, MODID);
    public static final DeferredRegister<CreativeModeTab> TABS =
            DeferredRegister.create(Registries.CREATIVE_MODE_TAB, MODID);

    public static final RegistryObject<Item> GLOVE =
            ITEMS.register("arc_glove", () -> new GloveItem(new Item.Properties().stacksTo(1)));

    public static final RegistryObject<CreativeModeTab> TAB = TABS.register("main", () ->
            CreativeModeTab.builder()
                    .title(Component.translatable("itemGroup.arcglove"))
                    .icon(() -> new ItemStack(GLOVE.get()))
                    .displayItems((params, out) -> {
                        ItemStack full = new ItemStack(GLOVE.get());
                        GloveItem.setEnergy(full, GloveItem.MAX_ENERGY);
                        out.accept(full);
                    })
                    .build());

    public ArcGlove() {
        IEventBus bus = FMLJavaModLoadingContext.get().getModEventBus();
        ITEMS.register(bus);
        TABS.register(bus);
    }

    /**
     * Arc Glove: one item, three forms (BASE / BLADE / BLASTER).
     * Shift + right-click cycles the form. Energy is stored on the stack.
     */
    public static class GloveItem extends Item {
        public static final int MAX_ENERGY = 1000;
        public static final int REDSTONE_CHARGE = 250;
        public static final int SLASH_COST = 40;
        public static final int BLAST_COST = 120;
        public static final int WINDUP_TICKS = 12;   // minimum charge before a shot can fire
        public static final int FULL_CHARGE_TICKS = 40;
        public static final double BLAST_RANGE = 32.0;

        public enum Form {
            BASE, BLADE, BLASTER;
            public Form next() { return values()[(ordinal() + 1) % values().length]; }
        }

        private static final String TAG_FORM = "Form";
        private static final String TAG_ENERGY = "Energy";

        public GloveItem(Properties props) {
            super(props);
        }

        // ---------- stored data ----------

        public static Form getForm(ItemStack s) {
            CompoundTag t = s.getTag();
            int i = t == null ? 0 : t.getInt(TAG_FORM);
            return Form.values()[Math.floorMod(i, Form.values().length)];
        }

        public static void setForm(ItemStack s, Form f) {
            s.getOrCreateTag().putInt(TAG_FORM, f.ordinal());
        }

        public static int getEnergy(ItemStack s) {
            CompoundTag t = s.getTag();
            return t == null ? 0 : t.getInt(TAG_ENERGY);
        }

        public static void setEnergy(ItemStack s, int e) {
            s.getOrCreateTag().putInt(TAG_ENERGY, Math.max(0, Math.min(MAX_ENERGY, e)));
        }

        // ---------- use ----------

        @Override
        public InteractionResultHolder<ItemStack> use(Level level, Player player, InteractionHand hand) {
            ItemStack stack = player.getItemInHand(hand);

            // Shift + right-click: change form
            if (player.isShiftKeyDown()) {
                Form next = getForm(stack).next();
                setForm(stack, next);
                if (!level.isClientSide) {
                    player.displayClientMessage(Component.literal("Form: " + next.name()), true);
                    level.playSound(null, player.blockPosition(), SoundEvents.BEACON_ACTIVATE,
                            SoundSource.PLAYERS, 0.6f, 1.6f);
                    ((ServerLevel) level).sendParticles(ParticleTypes.ELECTRIC_SPARK,
                            player.getX(), player.getY() + 1.0, player.getZ(), 20, 0.4, 0.5, 0.4, 0.2);
                }
                return InteractionResultHolder.sidedSuccess(stack, level.isClientSide);
            }

            switch (getForm(stack)) {
                case BASE:
                    return rechargeFromOffhand(level, player, hand, stack);
                case BLADE:
                    if (getEnergy(stack) < SLASH_COST) return fail(level, player, stack);
                    if (!level.isClientSide) slash((ServerLevel) level, player, stack);
                    player.getCooldowns().addCooldown(this, 12);
                    player.swing(hand, true);
                    return InteractionResultHolder.sidedSuccess(stack, level.isClientSide);
                case BLASTER:
                    if (getEnergy(stack) < BLAST_COST) return fail(level, player, stack);
                    player.startUsingItem(hand); // windup; fires on release
                    return InteractionResultHolder.consume(stack);
            }
            return InteractionResultHolder.pass(stack);
        }

        private InteractionResultHolder<ItemStack> fail(Level level, Player player, ItemStack stack) {
            if (!level.isClientSide) {
                player.displayClientMessage(Component.literal("Out of energy"), true);
                level.playSound(null, player.blockPosition(), SoundEvents.DISPENSER_FAIL,
                        SoundSource.PLAYERS, 0.8f, 1.0f);
            }
            return InteractionResultHolder.fail(stack);
        }

        /** Base form: hold redstone in the other hand and right-click to recharge. */
        private InteractionResultHolder<ItemStack> rechargeFromOffhand(Level level, Player player,
                                                                      InteractionHand hand, ItemStack stack) {
            InteractionHand other = hand == InteractionHand.MAIN_HAND ? InteractionHand.OFF_HAND : InteractionHand.MAIN_HAND;
            ItemStack fuel = player.getItemInHand(other);
            if (fuel.is(Items.REDSTONE) && getEnergy(stack) < MAX_ENERGY) {
                if (!level.isClientSide) {
                    setEnergy(stack, getEnergy(stack) + REDSTONE_CHARGE);
                    if (!player.getAbilities().instabuild) fuel.shrink(1);
                    level.playSound(null, player.blockPosition(), SoundEvents.AMETHYST_BLOCK_CHIME,
                            SoundSource.PLAYERS, 0.8f, 1.4f);
                    ((ServerLevel) level).sendParticles(ParticleTypes.ELECTRIC_SPARK,
                            player.getX(), player.getY() + 1.0, player.getZ(), 12, 0.3, 0.4, 0.3, 0.1);
                }
                return InteractionResultHolder.sidedSuccess(stack, level.isClientSide);
            }
            return InteractionResultHolder.pass(stack);
        }

        // ---------- blade ----------

        private void slash(ServerLevel level, Player player, ItemStack stack) {
            setEnergy(stack, getEnergy(stack) - SLASH_COST);
            Vec3 look = player.getLookAngle();
            Vec3 origin = player.getEyePosition();

            AABB box = player.getBoundingBox().inflate(3.5, 1.0, 3.5);
            List<LivingEntity> targets = level.getEntitiesOfClass(LivingEntity.class, box,
                    e -> e != player && e.isAlive() && !e.isAlliedTo(player));
            for (LivingEntity e : targets) {
                Vec3 to = e.getBoundingBox().getCenter().subtract(origin);
                if (to.length() > 4.0) continue;
                if (to.normalize().dot(look) < 0.5) continue; // roughly a 120 degree cone
                e.hurt(level.damageSources().playerAttack(player), 8.0f);
                e.knockback(0.6, -look.x, -look.z);
            }

            // crescent of sparks in front of the player
            Vec3 right = look.cross(new Vec3(0, 1, 0)).normalize();
            for (int i = -8; i <= 8; i++) {
                double a = i / 8.0;
                Vec3 p = origin.add(look.scale(2.2 - Math.abs(a) * 0.8)).add(right.scale(a * 2.0)).add(0, -0.3, 0);
                level.sendParticles(ParticleTypes.END_ROD, p.x, p.y, p.z, 1, 0, 0, 0, 0);
                level.sendParticles(ParticleTypes.ELECTRIC_SPARK, p.x, p.y, p.z, 2, 0.05, 0.05, 0.05, 0.1);
            }
            level.sendParticles(ParticleTypes.SWEEP_ATTACK, origin.x + look.x * 1.5, origin.y - 0.2 + look.y * 1.5,
                    origin.z + look.z * 1.5, 1, 0, 0, 0, 0);
            level.playSound(null, player.blockPosition(), SoundEvents.PLAYER_ATTACK_SWEEP,
                    SoundSource.PLAYERS, 1.0f, 1.3f);
        }

        // ---------- blaster ----------

        @Override
        public UseAnim getUseAnimation(ItemStack stack) {
            return UseAnim.BOW;
        }

        @Override
        public int getUseDuration(ItemStack stack) {
            return 72000;
        }

        /** Windup effects while charging. Swap these for real animations later. */
        @Override
        public void onUseTick(Level level, LivingEntity user, ItemStack stack, int remaining) {
            if (level.isClientSide || !(level instanceof ServerLevel sl)) return;
            int charge = getUseDuration(stack) - remaining;
            if (charge % 2 == 0) {
                Vec3 hand = user.getEyePosition().add(user.getLookAngle().scale(0.8)).add(0, -0.3, 0);
                double spread = Math.max(0.05, 0.6 - charge * 0.015);
                sl.sendParticles(ParticleTypes.ELECTRIC_SPARK, hand.x, hand.y, hand.z, 3, spread, spread, spread, 0.02);
            }
            if (charge == WINDUP_TICKS) {
                sl.playSound(null, user.blockPosition(), SoundEvents.BEACON_POWER_SELECT,
                        SoundSource.PLAYERS, 0.7f, 1.8f);
            }
        }

        @Override
        public void releaseUsing(ItemStack stack, Level level, LivingEntity user, int remaining) {
            if (!(user instanceof Player player) || level.isClientSide) return;
            int charge = getUseDuration(stack) - remaining;
            if (charge < WINDUP_TICKS) return; // released too early, no shot, no cost
            if (getEnergy(stack) < BLAST_COST) return;

            float power = Math.min(charge, FULL_CHARGE_TICKS) / (float) FULL_CHARGE_TICKS;
            setEnergy(stack, getEnergy(stack) - BLAST_COST);
            fireBlast((ServerLevel) level, player, power);
            player.getCooldowns().addCooldown(this, 15);
        }

        private void fireBlast(ServerLevel level, Player player, float power) {
            Vec3 start = player.getEyePosition();
            Vec3 look = player.getLookAngle();
            Vec3 end = start.add(look.scale(BLAST_RANGE));

            HitResult blockHit = level.clip(new ClipContext(start, end,
                    ClipContext.Block.COLLIDER, ClipContext.Fluid.NONE, player));
            if (blockHit.getType() != HitResult.Type.MISS) end = blockHit.getLocation();

            AABB sweep = player.getBoundingBox().expandTowards(end.subtract(start)).inflate(1.0);
            EntityHitResult entityHit = ProjectileUtil.getEntityHitResult(level, player, start, end, sweep,
                    e -> e.isAlive() && !e.isSpectator() && e.isPickable() && e != player);
            Vec3 impact = end;
            if (entityHit != null) {
                impact = entityHit.getLocation();
                Entity target = entityHit.getEntity();
                target.hurt(level.damageSources().playerAttack(player), 6.0f + power * 10.0f);
                if (target instanceof LivingEntity le) le.knockback(0.5 + power, -look.x, -look.z);
            }

            // beam of particles, thicker with more charge
            double dist = start.distanceTo(impact);
            Vec3 from = start.add(0, -0.25, 0).add(look.scale(0.8));
            for (double d = 0; d < dist; d += 0.4) {
                Vec3 p = from.add(look.scale(d));
                level.sendParticles(ParticleTypes.END_ROD, p.x, p.y, p.z, 1, 0, 0, 0, 0);
                if (power > 0.6f) {
                    level.sendParticles(ParticleTypes.ELECTRIC_SPARK, p.x, p.y, p.z, 1, 0.1, 0.1, 0.1, 0.05);
                }
            }
            level.sendParticles(ParticleTypes.FLASH, impact.x, impact.y, impact.z, 1, 0, 0, 0, 0);
            level.sendParticles(ParticleTypes.EXPLOSION, impact.x, impact.y, impact.z, 1, 0, 0, 0, 0);
            level.playSound(null, player.blockPosition(), SoundEvents.FIREWORK_ROCKET_BLAST,
                    SoundSource.PLAYERS, 1.2f, 0.7f + (1f - power) * 0.5f);
            level.playSound(null, player.blockPosition(), SoundEvents.LIGHTNING_BOLT_IMPACT,
                    SoundSource.PLAYERS, 0.4f, 1.8f);
        }

        // ---------- energy bar + tooltip ----------

        @Override
        public boolean isBarVisible(ItemStack stack) {
            return true;
        }

        @Override
        public int getBarWidth(ItemStack stack) {
            return Math.round(13.0f * getEnergy(stack) / MAX_ENERGY);
        }

        @Override
        public int getBarColor(ItemStack stack) {
            return 0x00E5FF;
        }

        @Override
        public void appendHoverText(ItemStack stack, @Nullable Level level, List<Component> tips, TooltipFlag flag) {
            tips.add(Component.literal("Form: " + getForm(stack).name()).withStyle(ChatFormatting.AQUA));
            tips.add(Component.literal("Energy: " + getEnergy(stack) + " / " + MAX_ENERGY).withStyle(ChatFormatting.GRAY));
            tips.add(Component.literal("Shift + right-click: change form").withStyle(ChatFormatting.DARK_GRAY));
            tips.add(Component.literal("Base form + redstone in other hand: recharge").withStyle(ChatFormatting.DARK_GRAY));
        }
    }
}
```

## src/main/resources/META-INF/mods.toml

```toml
modLoader="javafml"
loaderVersion="[47,)"
license="All Rights Reserved"

[[mods]]
modId="arcglove"
version="1.0.0"
displayName="Arc Glove"
description='''A tech glove that transforms between a blade and an energy blaster.'''

[[dependencies.arcglove]]
modId="neoforge"
mandatory=true
versionRange="[47.1,)"
ordering="NONE"
side="BOTH"

[[dependencies.arcglove]]
modId="minecraft"
mandatory=true
versionRange="[1.20.1,1.21)"
ordering="NONE"
side="BOTH"
```

## src/main/resources/pack.mcmeta

```json
{ "pack": { "description": "Arc Glove resources", "pack_format": 15 } }
```

## src/main/resources/assets/arcglove/lang/en_us.json

```json
{
  "item.arcglove.arc_glove": "Arc Glove",
  "itemGroup.arcglove": "Arc Glove"
}
```

## src/main/resources/assets/arcglove/models/item/arc_glove.json

```json
{
  "parent": "item/generated",
  "textures": { "layer0": "arcglove:item/arc_glove" }
}
```

## .github/workflows/main.yml

```yaml
name: Build

on:
  push:
  pull_request:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v3
      - name: Build
        run: |
          chmod +x gradlew
          ./gradlew build
      - uses: actions/upload-artifact@v4
        with:
          name: arcglove-jar
          path: build/libs/*.jar
```

## src/main/resources/assets/arcglove/textures/item/arc_glove.png

This is the glove texture (32x32 PNG) stored as base64 text. Decode it back to a PNG at the path above, for example by pasting the text into any base64-to-image site, or on a computer:

```
base64 -d arc_glove.b64 > arc_glove.png
```

```base64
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
```
