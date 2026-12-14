<script setup lang="ts">
interface IProps {
  href?: string
  theme?: 'primary' | 'secondary'
  size?: 's' | 'm'
}

const props = withDefaults(defineProps<IProps>(), {
  theme: 'primary',
  size: 'm',
})

const modifyStyle = computed(() => {
  return [
    {
      [`button--${props.theme}`]: props.theme,
      [`button--size-${props.size}`]: props.size,
    },
  ]
})
</script>

<template>
  <component
    :is="href ? 'a' : 'button'"
    class="button"
    :class="modifyStyle"
    :href="href"
    :type="!href ? 'button' : undefined"
  >
    <span
      v-if="$slots.default"
      class="button__text"
    >
      <slot />
    </span>
    <span
      v-if="$slots.append"
      class="button__append"
    >
      <slot name="append" />
    </span>
  </component>
</template>

<style lang="scss">
.button {
  display: flex;
  gap: rem(10);
  align-items: center;
  justify-content: center;
  padding-inline: rem(46);
  white-space: nowrap;
  border-radius: rem(10);
  transition: all 0.3s ease-in-out;

  &--size-s {
    @include adaptive-value('height', 72, 62);
  }

  &--size-m {
    @include adaptive-value('height', 75, 62);
  }

  &--primary {
    color: var(--color-white);
    background-color: var(--color-accent);
  }

  &--secondary {
    color: var(--color-main);
    background-color: var(--color-white);
  }
}
</style>
