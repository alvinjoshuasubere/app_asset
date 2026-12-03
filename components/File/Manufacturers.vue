<template>
  <div class="my-3" id="requests-view">
    <div class="mt-3">
      <b-row>
        <b-col>
          <nav class="breadcrumb-container ml-4">
            <a href="#" class="breadcrumb-link">Home</a>
            <span class="breadcrumb-separator">▶</span>
            <a href="#" class="breadcrumb-link">File</a>
            <span class="breadcrumb-separator">▶</span>
            <span class="breadcrumb-current">Manufacturers</span>
          </nav>
          <b-card class="cardProfile mainContent">
            <b-row>
              <b-col cols="12" md="6">
                <b-form-group
                  label-size="md"
                  label-for="filterEmpInput"
                  class="mb-0"
                >
                  <b-input-group size="md">
                    <b-form-input
                      v-model="filter"
                      type="search"
                      id="filterEmpInput"
                      class="searchbar"
                      placeholder="Type to Search"
                      debounce="500"
                    ></b-form-input>
                    <b-input-group-append>
                      <b-button
                        v-if="filter"
                        variant="outline-secondary"
                        @click="filter = ''"
                        title="Clear"
                      >
                        ✕
                      </b-button>
                    </b-input-group-append>
                  </b-input-group>
                </b-form-group>
              </b-col>

              <b-col cols="6" md="3" class="d-flex align-items-end">
                <div class="d-flex">
                  <!-- <b-dropdown
                    id="statusDropdown"
                    text="Filter by Status"
                    variant="outline-secondary"
                    menu-class="dropdown-menu-sm"
                    toggle-class="btn-sm"
                    class="dropdown-sm mr-2"
                    style="font-size: 13px"
                  >
                    <b-form-checkbox-group
                      id="status_group"
                      name="status-filter"
                      class="pl-2"
                      style="font-size: 13px"
                      stacked
                      v-model="reportStatusFilter"
                      :options="statusOptions"
                      @change="filterByStatus"
                    >
                    </b-form-checkbox-group>
                  </b-dropdown> -->

                  <b-button
                    size="sm"
                    variant="outline-dark"
                    @click="clearFilter()"
                    title="Reload Filter"
                    v-b-tooltip.hover
                    style="font-size: 13px"
                  >
                    <font-awesome-icon icon="rotate-right" class="mr-2" />
                    Reload
                  </b-button>
                </div>
              </b-col>

              <!-- Right: Create New MTOP -->
              <b-col
                cols="6" md="3"
                class="d-flex align-items-end justify-content-end"
              >
                <b-button
                  class="defaultBtn"
                  style="background: #0b345f; font-size: 13px"
                  v-b-tooltip.hover
                  title="Create MTOP"
                  @click="$bvModal.show('bv-modal-create')"
                >
                  <font-awesome-icon icon="circle-plus" class="icon" />
                  Add New Manufacturer
                </b-button>
              </b-col>
            </b-row>

            <!-- table employees -->
            <b-table
              id="empTable"
              class="tableAsset my-3"
              style="font-size: 12px"
              head-variant="light"
              show-empty
              stacked="md"
              small
              select-mode="single"
              sticky-header
              no-border-collapse
              :items="paginatedItems"
              :fields="fields"
              :sort-by.sync="sortBy"
              :sort-desc.sync="sortDesc"
              :sort-direction="sortDirection"
              :busy.sync="isBusy"
            >
              <template #table-busy>
                <div class="text-center text-secondary my-2">
                  <b-spinner class="align-middle"></b-spinner>
                  <strong>&nbsp;Loading...</strong>
                </div>
              </template>
              <template v-slot:cell(is_active)="row">
                <b-badge
                  :variant="row.item.is_active ? 'success' : 'secondary'"
                >
                  {{ row.item.is_active ? "Active" : "Inactive" }}
                </b-badge>
              </template>
              <template v-slot:cell(actions)="row">
                <b-dropdown class="dropdownBtn" right variant="link" no-caret>
                  <template #button-content>
                    <font-awesome-icon icon="bars" />
                  </template>
                  <b-dropdown-header class="dropdown-header">
                    Actions
                  </b-dropdown-header>
                  <b-dropdown-item-button @click="openEditModal(row.item)">
                    <font-awesome-icon
                      icon="pen-to-square"
                      class="viewIcon mr-2"
                      small
                    />Edit
                  </b-dropdown-item-button>
                </b-dropdown>
              </template>
              <!-- <template v-slot:cell(FullName)="row">
                  <span
                    ><b>{{ row.item.FullName }}</b></span
                  >
                  <br />
                  <small>{{ row.item.Address }}</small>
                </template> -->
              <!-- <template v-slot:cell(AppStatus)="row">
                  <b-badge
                    :class="[
                      'statusDesign',
                      'd-block',
                      row.item.AppStatus.toLowerCase() + 'Stat',
                    ]"
                    >&nbsp;{{ row.item.AppStatus }}
                  </b-badge>
                </template>
                <template v-slot:cell(actions)="row">
                  <b-dropdown class="dropdownBtn" right variant="link" no-caret>
                    <template #button-content>
                      <font-awesome-icon icon="ellipsis-vertical" />
                    </template>
                    <b-dropdown-header class="dropdown-header">
                      Actions
                    </b-dropdown-header>
                    <b-dropdown-item-button @click="openEditModal(row)">
                      <font-awesome-icon
                        icon="pen-to-square"
                        class="viewIcon mr-2"
                        small
                      />Edit</b-dropdown-item-button
                    >
                    <b-dropdown-item-button @click="getOwnerID(row.item)">
                      <font-awesome-icon
                        icon="eye"
                        class="viewIcon mr-2"
                        small
                      />View MTOP</b-dropdown-item-button
                    >
                  </b-dropdown>
                </template> -->
              <!-- <template v-slot:table-caption>
                  <b-row align-h="end">
                    <b-col cols="6">{{ bottomLabel }}</b-col>
                    <b-col cols="6">
                      <b-pagination
                        v-model="currentPage"
                        class="mr-2"
                        :total-rows="totalRows"
                        :per-page="perPage"
                        pills
                        align="right"
                        size="sm"
                      ></b-pagination>
                    </b-col>
                  </b-row>
                </template> -->
              <template v-slot:table-caption>
                <b-row align-h="end">
                  <b-col cols="6">{{ bottomLabel }}</b-col>
                  <b-col cols="6">
                    <b-pagination
                      v-model="currentPage"
                      class="mr-2"
                      :total-rows="totalRows"
                      :per-page="perPage"
                      pills
                      align="right"
                      size="sm"
                    ></b-pagination>
                  </b-col>
                </b-row>
              </template>
            </b-table>
          </b-card>
        </b-col>
      </b-row>
    </div>
    <b-alert
      :show="alert.showAlert"
      dismissible
      :variant="alert.variant"
      @dismissed="alert.showAlert = null"
    >
      <font-awesome-icon
        :icon="
          alert.variant == 'success' ? 'circle-check' : 'circle-exclamation'
        "
        class="mr-1 alert-font"
      />
      {{ alert.message }}
    </b-alert>

    <!-- Add/Edit Manufacturer Modal -->
    <b-modal
      id="bv-modal-create"
      :title="isEditMode ? 'Edit Manufacturer' : 'Add New Manufacturer'"
      header-class="assetColor"
      no-close-on-backdrop
      @hidden="resetForm"
    >
      <template #modal-title>
        <div class="modal-title-header">
          <div class="modal-title-icon">
            <font-awesome-icon
              :icon="isEditMode ? 'pen-to-square' : 'circle-plus'"
            />
          </div>
          <div class="modal-title-text">
            <span class="modal-title-main">{{
              isEditMode ? "Edit Manufacturer" : "Add New Manufacturer"
            }}</span>
            <span class="modal-title-desc"
              >Enter manufacturer details below</span
            >
          </div>
        </div>
      </template>
      <b-form>
        <b-form-group label="Manufacturer Name" label-for="manufacturerName">
          <b-form-input
            id="manufacturerName"
            v-model="manufacturerForm.manufacturerName"
            placeholder="Enter manufacturer name"
            required
          ></b-form-input>
        </b-form-group>

        <b-form-group v-if="isEditMode" label="Status">
          <b-form-checkbox v-model="manufacturerForm.isActive">
            Active
          </b-form-checkbox>
        </b-form-group>
      </b-form>
      <template v-slot:modal-footer>
        <div>
          <b-button size="sm" class="greyBtn mr-2" @click="resetForm()"
            >Cancel</b-button
          >
          <b-button
            :disabled="isSaving"
            @click="saveManufacturer"
            size="sm"
            class="primaryBtn"
          >
            <b-spinner v-if="isSaving" small></b-spinner>
            {{ isSaving ? "Saving..." : "Save" }}
          </b-button>
        </div>
      </template>
    </b-modal>
  </div>
</template>

<script>
import axios from "axios";
// import "vue2-daterange-picker/dist/vue2-daterange-picker.css";

export default {
  layout: "sidebar",
  components: {},
  async created() {},
  data() {
    return {
      showLoading: false,
      currentPage: 1,
      perPage: 10,
      isBusy: false,
      sortDesc: false,
      sortDirection: "asc",
      sortBy: "manufacturer_name",
      filter: "",
      manufacturersList: [],
      isActive: 1,
      isEditMode: false,
      editingId: null,
      manufacturerForm: {
        manufacturerName: "",
        isActive: true,
      },
      isSaving: false,
      alert: {
        showAlert: 0,
        variant: "",
        message: "",
      },
      fields: [
        {
          key: "manufacturer_name",
          label: "MANUFACTURER NAME",
          sortable: true,
          sortDirection: "desc",
          class: "text-left",
          thStyle: { width: "60%" },
          tdStyle: { width: "60%" },
        },
        // {
        //   key: "manufacturer_address",
        //   label: "ADDRESS",
        //   sortable: true,
        //   sortDirection: "desc",
        //   class: "text-left",
        //   thStyle: { width: "20%" },
        //   tdStyle: { width: "20%" },
        // },
        {
          key: "is_active",
          label: "STATUS",
          sortable: true,
          sortDirection: "desc",
          class: "text-left",
          thStyle: { width: "10%" },
          tdStyle: { width: "10%" },
        },
        {
          key: "actions",
          label: "Actions",
          sortable: false,
          class: "text-center",
          thStyle: { width: "10%" },
          tdStyle: { width: "10%" },
        },
      ],
    };
  },
  computed: {
    filteredItems() {
      const query = (this.filter || "").trim().toLowerCase();
      if (!query) return this.manufacturersList;
      return this.manufacturersList.filter(item =>
        String(item.manufacturer_name || "").toLowerCase().includes(query)
      );
    },

    paginatedItems() {
      const start = (this.currentPage - 1) * this.perPage;
      const end = start + this.perPage;
      return this.filteredItems.slice(start, end);
    },

    totalRows() {
      return this.filteredItems.length;
    },
    bottomLabel() {
      let end = this.perPage * this.currentPage;
      let start = end - this.perPage + 1;

      if (end > this.filteredItems.length) {
        end = this.filteredItems.length;
      }
      if (this.filteredItems.length === 0) {
        start = 0;
      }
      return `Showing ${start} to ${end} of ${this.filteredItems.length} entries`;
    },
  },
  watch: {
    filter() {
      this.currentPage = 1;
    },
  },
  async mounted() {
    await this.getManufacturers();
  },
  methods: {
    async getManufacturers() {
      this.isBusy = true;
      this.showLoading = true;
      try {
        const res = await this.$axios.get(
          `${
            this.$axios.defaults.baseURL
          }/file-maintenance/manufacturers/get-all?manufacturer=${
            ""
          }&isActive=${this.isActive}`
        );
        this.manufacturersList = res.data || [];
        this.currentPage = 1;
      } catch (error) {
        console.error("Failed to load Manufacturers", error);
        this.alert = {
          showAlert: true,
          variant: "danger",
          message: "Failed to load manufacturers data",
        };
      } finally {
        this.isBusy = false;
        this.showLoading = false;
      }
    },
    async addManufacturer(data) {
      try {
        const res = await this.$axios.post(
          `${this.$axios.defaults.baseURL}/file-maintenance/manufacturers/add`,
          {
            ManufacturerName: data.ManufacturerName,
            CreatedBy: data.CreatedBy,
          }
        );
        return res.data;
      } catch (error) {
        console.error("Failed to add manufacturer", error);
        throw error;
      }
    },
    async updateManufacturer(id, data) {
      try {
        const res = await this.$axios.put(
          `${this.$axios.defaults.baseURL}/file-maintenance/manufacturers/update/${id}`,
          {
            ManufacturerName: data.ManufacturerName,
            IsActive: data.IsActive,
            UpdatedBy: data.UpdatedBy,
          }
        );
        return res.data;
      } catch (error) {
        console.error(error.response.data.error, "danger");
        throw error;
      }
    },
    openEditModal(manufacturer) {
      this.isEditMode = true;
      this.editingId = manufacturer.manufacturer_id;
      this.manufacturerForm = {
        manufacturerName: manufacturer.manufacturer_name,
        isActive: manufacturer.is_active,
      };
      this.$bvModal.show("bv-modal-create");
    },
    resetForm() {
      this.isEditMode = false;
      this.editingId = null;
      this.manufacturerForm = {
        manufacturerName: "",
        isActive: true,
      };
      this.$bvModal.hide("bv-modal-create");
    },
    async saveManufacturer() {
      try {
        if (!this.manufacturerForm.manufacturerName) {
          this.showAlert("Please enter manufacturer name", "warning");
          return;
        }

        this.isSaving = true;
        if (this.isEditMode) {
          await this.updateManufacturer(this.editingId, {
            ManufacturerName: this.manufacturerForm.manufacturerName,
            IsActive: this.manufacturerForm.isActive ? 1 : 0,
            UpdatedBy: localStorage.id,
          });
          this.showAlert("Manufacturer updated successfully!", "success");
        } else {
          await this.addManufacturer({
            ManufacturerName: this.manufacturerForm.manufacturerName,
            CreatedBy: localStorage.id,
          });
          this.showAlert("Manufacturer added successfully!", "success");
        }

        this.resetForm();
        await this.getManufacturers();
      } catch (error) {
        this.showAlert(error.response.data.error, "danger");
      } finally {
        this.isSaving = false;
      }
    },
    showAlert(message, variant) {
      this.alert = {
        showAlert: true,
        variant,
        message,
      };
    },
    clearFilter() {
      this.filter = "";
      this.currentPage = 1;
      this.getManufacturers();
    },
  },
};
</script>

<style>
.reportrange-text[data-v-8cc9549e] {
  background: #fff;
  cursor: pointer;
  padding: 5px 10px;
  border: 1px solid #ccc;
  width: 100%;
  height: 2rem;
  font-size: 12px;
  text-align: center;
}
.daterangepicker.show-ranges .drp-calendar.left {
  position: relative;
  right: 8px;
}

.daterangepicker.show-ranges .drp-calendar.left {
  border-left: 0px solid #ddd;
}

.daterangepicker .ranges li.active {
  background-color: #28a745;
  color: #fff;
}
.daterangepicker td.active,
.daterangepicker td.active:hover {
  background-color: #28a745;
  border-color: transparent;
  color: #fff;
}
</style>
