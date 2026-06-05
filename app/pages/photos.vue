<script lang="ts" setup>
useHead({ title: $t('title.photos') })

definePageMeta({ key: 'photos-page' })

const router = useRouter()
const { photos } = usePhotos()
</script>

<template>
  <div class="relative h-svh w-full">
    <GlassButton
      class="absolute top-4 left-4 z-10"
      icon="tabler:home"
      @click="router.push('/')"
    />
    <div class="h-svh px-1">
      <ClientOnly>
        <MasonryRoot
          :photos="photos"
          columns="auto"
          :hide-header="true"
          :return-route="'/photos'"
        />
        <template #fallback>
          <div
            class="fixed inset-0 flex flex-col gap-4 items-center justify-center"
          >
            <LoaderAvatar />
            <span class="text-base font-medium text-neutral-500">
              {{ $t('ui.loading') || 'LOADING' }}
            </span>
          </div>
        </template>
      </ClientOnly>
    </div>
  </div>
</template>
