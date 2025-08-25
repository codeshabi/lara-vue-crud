<script lang="ts" setup>
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head } from '@inertiajs/vue3';
import Button from '@/components/ui/button/Button.vue';
import { useForm } from '@inertiajs/vue3'


interface Product{
    id: number;
    name:string;
    price:number;
    description:string;
}
const props = defineProps<{product: Product}>();

 const form = useForm({
    name: props.product.name,
    price: props.product.price,
    description: props.product.description,
    });

const handleSubmit = () => {
    form.put(route('products.update', {product: props.product}));
};

</script>

<template>
    <Head title="Edit a Product" />
    <AppLayout :breadcrumbs="[{title: 'Edit a product',  href: `/products/${props.product.id}/edit`, }]">
        <div class="p-4">
            <form @submit.prevent="handleSubmit" class="w-8/12 space-y-4">
                <div class="space-y-2">
                    <label  for="Product name"> Name </label>
                    <input v-model="form.name" type="text" placeholder="Name" class="w-full border border-gray-300 rounded-md p-2"/>
                    <div v-if="form.errors.name" class="text-red-600">{{ form.errors.name }}</div>

                    <label  for="Product Price"> Price </label>
                    <input v-model="form.price" type="number" placeholder="Price" class="w-full border border-gray-300 rounded-md p-2"/>
                     <div v-if="form.errors.price" class="text-red-600">{{ form.errors.price }}</div>

                    <label  for="Product Description"> Description </label>
                    <input v-model="form.description" type="text" placeholder="Description" class="w-full border border-gray-300 rounded-md p-2"/>
                    <div v-if="form.errors.description" class="text-red-600">{{ form.errors.description }}</div>
                    <Button type="submit" :disabled="form.processing">Edit a Product</Button>
                </div>
            </form>
        </div>

        
        
    </AppLayout>
</template>
