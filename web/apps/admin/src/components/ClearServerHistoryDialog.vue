<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { ElMessage } from 'element-plus'
import { AppDialog } from '@santaizi/ui'
import { clearServerHistory, type ServerHistoryClearScope, type ServerRecord } from '@/api/adminApi'
import { notifyAPIError } from '@/composables/notify'

const DEFAULT_SCOPES: ServerHistoryClearScope[] = ['monitor']

const props = defineProps<{ modelValue: boolean; server?: ServerRecord }>()
const emit = defineEmits<{ 'update:modelValue': [boolean]; cleared: [number] }>()
const { t, te } = useI18n()

const submitting = ref(false)
const scopes = ref<ServerHistoryClearScope[]>([...DEFAULT_SCOPES])

const dirty = computed(() => {
  if (!props.modelValue) return false
  if (scopes.value.length !== DEFAULT_SCOPES.length) return true
  return scopes.value[0] !== DEFAULT_SCOPES[0]
})

const includeMetrics = computed(() => scopes.value.includes('metrics'))

watch(() => props.modelValue, (open) => {
  if (open) scopes.value = [...DEFAULT_SCOPES]
})

async function submit() {
  const target = props.server
  if (!target) return
  if (!scopes.value.length) {
    ElMessage.warning(t('clearHistoryScopeRequired'))
    return
  }
  submitting.value = true
  try {
    const result = await clearServerHistory(target.id, { scopes: [...scopes.value] })
    scopes.value = [...DEFAULT_SCOPES]
    emit('update:modelValue', false)
    emit('cleared', target.id)
    ElMessage.success(t('clearHistoryDone', { count: result.deleted }))
  } catch (error) {
    notifyAPIError(error, t as never, te)
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <AppDialog
    :model-value="modelValue"
    :title="`${t('clearServerHistory')} · ${server?.name || ''}`"
    mode="edit"
    :dirty="dirty"
    :submitting="submitting"
    width="min(460px, 94vw)"
    @update:model-value="emit('update:modelValue', $event)"
  >
    <el-form label-position="top" @submit.prevent="submit">
      <el-form-item :label="t('clearHistoryScope')">
        <el-checkbox-group v-model="scopes" class="clear-scope-list">
          <el-checkbox value="monitor">{{ t('clearHistoryScopeMonitor') }}</el-checkbox>
          <el-checkbox value="probe">{{ t('clearHistoryScopeProbe') }}</el-checkbox>
          <el-checkbox value="metrics">{{ t('clearHistoryScopeMetrics') }}</el-checkbox>
        </el-checkbox-group>
      </el-form-item>
      <el-alert
        v-if="includeMetrics"
        type="warning"
        show-icon
        :closable="false"
        :title="t('clearHistoryMetricsWarning')"
      />
    </el-form>
    <template #footer="{ close }">
      <el-button :disabled="submitting" @click="close()">{{ t('cancel') }}</el-button>
      <el-button type="danger" :loading="submitting" :disabled="!scopes.length" @click="submit">
        <i class="ri-eraser-line"></i>{{ t('clearAction') }}
      </el-button>
    </template>
  </AppDialog>
</template>

<style scoped>
.clear-scope-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
</style>
