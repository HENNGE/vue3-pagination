<template>
  <ul class="Pagination" role="navigation" aria-label="Pagination">
    <li v-if="!hideFirstButton" class="PaginationControl">
      <button
        type="button"
        class="ControlButton"
        aria-label="Go to first page"
        :aria-disabled="!isPrevControlsActive"
        @click="goToFirst"
      >
        <icon-page-first
          class="Control"
          :class="{ 'Control-active': isPrevControlsActive }"
          aria-hidden="true"
          focusable="false"
        />
      </button>
    </li>
    <li class="PaginationControl">
      <button
        type="button"
        class="ControlButton"
        aria-label="Go to previous page"
        :aria-disabled="!isPrevControlsActive"
        @click="goToPrev"
      >
        <icon-chevron-left
          class="Control"
          :class="{ 'Control-active': isPrevControlsActive }"
          aria-hidden="true"
          focusable="false"
        />
      </button>
    </li>
    <v-page
      v-for="page in pagination"
      :key="`pagination-page-${page}`"
      :page="page"
      :current="modelValue"
      :active-color="activeColor"
      @update="updatePageHandler"
    />
    <li class="PaginationControl">
      <button
        type="button"
        class="ControlButton"
        aria-label="Go to next page"
        :aria-disabled="!isNextControlsActive"
        @click="goToNext"
      >
        <icon-chevron-right
          class="Control"
          :class="{ 'Control-active': isNextControlsActive }"
          aria-hidden="true"
          focusable="false"
        />
      </button>
    </li>
    <li v-if="!hideLastButton" class="PaginationControl">
      <button
        type="button"
        class="ControlButton"
        aria-label="Go to last page"
        :aria-disabled="!isNextControlsActive"
        @click="goToLast"
      >
        <icon-page-last
          class="Control"
          :class="{ 'Control-active': isNextControlsActive }"
          aria-hidden="true"
          focusable="false"
        />
      </button>
    </li>
  </ul>
</template>

<script lang="ts">
import { defineComponent, computed } from 'vue';
import VPage from './atoms/VPage.vue';
import IconPageFirst from '../assets/icons/page-first.svg';
import IconPageLast from '../assets/icons/page-last.svg';
import IconChevronLeft from '../assets/icons/chevron-left.svg';
import IconChevronRight from '../assets/icons/chevron-right.svg';

export default defineComponent({
  name: 'VPagination',
  components: { IconPageFirst, IconChevronLeft, IconChevronRight, IconPageLast, VPage },
  props: {
    pages: {
      type: Number,
      default: 0,
    },
    rangeSize: {
      type: Number,
      default: 1,
    },
    modelValue: {
      type: Number,
      default: 0,
    },
    activeColor: {
      type: String,
      default: '#DCEDFF',
    },
    hideFirstButton: {
      type: Boolean,
      default: false,
    },
    hideLastButton: {
      type: Boolean,
      default: false,
    },
  },
  emits: ['update:modelValue'],

  setup(props, { emit }) {
    // pagination
    const pagination = computed((): (number | null)[] => {
      const res = [];
      const minPaginationElems = 5 + props.rangeSize * 2;

      let rangeStart = props.pages <= minPaginationElems ? 1 : props.modelValue - props.rangeSize;
      let rangeEnd =
        props.pages <= minPaginationElems ? props.pages : props.modelValue + props.rangeSize;

      rangeEnd = rangeEnd > props.pages ? props.pages : rangeEnd;
      rangeStart = rangeStart < 1 ? 1 : rangeStart;

      if (props.pages > minPaginationElems) {
        const isStartBoundaryReached = rangeStart - 1 < 3;
        const isEndBoundaryReached = props.pages - rangeEnd < 3;

        if (isStartBoundaryReached) {
          rangeEnd = minPaginationElems - 2;
          for (let i = 1; i < rangeStart; i++) {
            res.push(i);
          }
        } else {
          res.push(1);
          res.push(null);
        }

        if (isEndBoundaryReached) {
          rangeStart = props.pages - (minPaginationElems - 3);
          for (let i = rangeStart; i <= props.pages; i++) {
            res.push(i);
          }
        } else {
          for (let i = rangeStart; i <= rangeEnd; i++) {
            res.push(i);
          }
          res.push(null);
          res.push(props.pages);
        }
      } else {
        for (let i = rangeStart; i <= rangeEnd; i++) {
          res.push(i);
        }
      }

      return res;
    });

    function updatePageHandler(params: number) {
      emit('update:modelValue', params);
    }

    // controls
    const isPrevControlsActive = computed((): boolean => {
      return props.modelValue > 1;
    });
    const isNextControlsActive = computed((): boolean => {
      return props.modelValue < props.pages;
    });

    function goToFirst(): void {
      if (isPrevControlsActive.value) {
        emit('update:modelValue', 1);
      }
    }
    function goToPrev(): void {
      if (isPrevControlsActive.value) {
        emit('update:modelValue', props.modelValue - 1);
      }
    }

    function goToLast(): void {
      if (isNextControlsActive.value) {
        emit('update:modelValue', props.pages);
      }
    }
    function goToNext(): void {
      if (isNextControlsActive.value) {
        emit('update:modelValue', props.modelValue + 1);
      }
    }

    return {
      pagination,
      updatePageHandler,
      isPrevControlsActive,
      isNextControlsActive,
      goToFirst,
      goToLast,
      goToPrev,
      goToNext,
    };
  },
});
</script>

<style scoped lang="scss">
@import './src/assets/styles/_settings.scss';

.Pagination {
  display: flex;
  flex-flow: row;
  flex-wrap: wrap;
  align-items: center;
  margin: 0;
  padding: 0;
  list-style-type: none;
}

.PaginationControl {
  display: flex;
  align-items: center;
}

.ControlButton {
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  padding: 0;
  cursor: not-allowed;

  &[aria-disabled='false'],
  &:not([aria-disabled]) {
    cursor: pointer;
  }
}

.Control {
  position: relative;
  display: block;
  width: 18px;
  height: 18px;
  margin: 0 2px;
  fill: $grey_01;

  &-active {
    fill: $black_01;
    transition: fill 0.2s ease-in-out;

    .ControlButton:hover & {
      fill: $black_00;
      transition: fill 0.2s ease-in-out;
    }
  }
}
</style>
