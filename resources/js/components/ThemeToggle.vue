<script setup lang="ts">
import { Moon, Sun } from '@lucide/vue';
import { computed } from 'vue';
import { Switch } from '@/components/ui/switch';
import {
    Tooltip,
    TooltipContent,
    TooltipProvider,
    TooltipTrigger,
} from '@/components/ui/tooltip';
import { useAppearance } from '@/composables/useAppearance';

const { resolvedAppearance, updateAppearance } = useAppearance();

const isDark = computed<boolean>({
    get: () => resolvedAppearance.value === 'dark',
    set: (value) => updateAppearance(value ? 'dark' : 'light'),
});
</script>

<template>
    <TooltipProvider :delay-duration="300">
        <Tooltip>
            <TooltipTrigger as-child>
                <div class="flex items-center gap-1.5">
                    <Sun
                        class="size-4 text-muted-foreground"
                        aria-hidden="true"
                    />
                    <Switch
                        v-model="isDark"
                        aria-label="Toggle dark mode"
                        class="h-5 w-9"
                        thumb-class="size-[1.125rem] text-foreground data-[state=checked]:translate-x-4"
                    >
                        <template #thumb>
                            <Moon v-if="isDark" class="size-3" />
                            <Sun v-else class="size-3" />
                        </template>
                    </Switch>
                    <Moon
                        class="size-4 text-muted-foreground"
                        aria-hidden="true"
                    />
                </div>
            </TooltipTrigger>
            <TooltipContent>
                <p>Switch to {{ isDark ? 'light' : 'dark' }} mode</p>
            </TooltipContent>
        </Tooltip>
    </TooltipProvider>
</template>
