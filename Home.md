## Welcome to the Chai-1 Experiments wiki!


This Wiki details information associated with experiments with [Chai-1](https://www.chaidiscovery.com/blog/introducing-chai-1) a new multi-modal foundation model for molecular structure prediction that performs at the state-of-the-art across a variety of tasks relevant to drug discovery. Use the Navigation Bar to the right for specific sections.

## Motivations

There is [web-based version](https://lab.chaidiscovery.com/auth/login?callbackUrl=https%3A%2F%2Flab.chaidiscovery.com%2Fdashboard)  but to take advantage of its capability we though it best to use the command-line version to use it at scale. There is a Github repo for the software which contains a Docker build file along with the code necessary to run it from the command line. The Docker file needs to be built into an image and while that is fine I chose to create the necessary conda environment as a first approach since it's more direct.

## Instance Type

At first I trued a g4dn.xlarge instance because it was a cheap GPU - a Tesla T4 I believe. This turned out to be NOT good because it doesn't support the bfloat16 capability that Chai-1 needs. Unfortunately, I didn't read the repo instructions carefully and encountered a "kernel error" during execution. Live and learn. I chased that down for a while before realizing it might be the float issue and then saw the note in the README notes. 

So I then moved over to a g5.2xlarge which has an A10. I think this is the most basic GPU that Chai-1 will run on and the notes seem to suggest that. I paired this with the Image [ami-07bbd862ab662ed21](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#Images:visibility=public-images;imageId=ami-07bbd862ab662ed21) since it seemed to be close to the requirements of Chai-1. This AMI ises Cuda 12.4 and Chai-1 uses 12.1 but it all seemed to have worked out. 

## Adjustments

Of course when you boot the system things need to be done to keep any conda environments you create from filling up the root partition. The AMI provides another volume in the /opt/dlami/nvme folder so as long as you specify something like /opt/dlami/nvme/conda as a prefix when installed conda then you will be fine. That said, this storage is ephemeral in the sense that it will go a way if you stop the instance and later restart it. (Terminate will just remove the instance entirely).

When you install conda it will give you the opportunity to specuy a home folder for conda. This could be /opt/dlami/nvme/conda since it will have more space. But again, if you want the conda install to persist through reboots then you'll need to plan accordingly.

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -p /opt/dlami/nvme/conda -b

# To get the base environment 
source ~/.bashrc
```

After that I created a new conda environment called "chai" 

```
conda create -n chai python=3.11.10 -y
conda activate chai
```

I then installed the Chai-1 repo 

```
pip install git+https://github.com/chaidiscovery/chai-lab.git
```

I then cloned the repo so I could run the example

```
git clone https://github.com/chaidiscovery/chai-lab.git
```

Then I ran the example as follows:

```
cd chai-lab
python examples/predict_structure.py 
```

Expect to see stuff like the following:

```
(chai) ubuntu@ip-172-31-15-226:/opt/dlami/nvme/chai-lab$ time python examples/predict_structure.py 
/opt/dlami/nvme/conda/envs/chai/lib/python3.11/site-packages/transformers/tokenization_utils_base.py:1617: FutureWarning: `clean_up_tokenization_spaces` was not set. It will be set to `True` by default. This behavior will be deprecated in transformers v4.45, and will be then set to `False` by default. For more details check this issue: https://github.com/huggingface/transformers/issues/31884
  warnings.warn(
Loading checkpoint shards: 100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 2/2 [00:00<00:00,  6.40it/s]
/opt/dlami/nvme/conda/envs/chai/lib/python3.11/site-packages/torch/export/_unlift.py:58: UserWarning: Attempted to insert a get_attr Node with no underlying reference in the owning GraphModule! Call GraphModule.add_submodule to add the necessary submodule, GraphModule.add_parameter to add the necessary Parameter, or nn.Module.register_buffer to add the necessary buffer
  getattr_node = gm.graph.get_attr(lifted_node)
/opt/dlami/nvme/conda/envs/chai/lib/python3.11/site-packages/torch/fx/graph.py:1460: UserWarning: Node _lifted_tensor_constant0_1 target _lifted_tensor_constant0 _lifted_tensor_constant0 of  does not reference an nn.Module, nn.Parameter, or buffer, which is what 'get_attr' Nodes typically target
  warnings.warn(f'Node {node} target {node.target} {atom} of {seen_qualname} does '
/opt/dlami/nvme/conda/envs/chai/lib/python3.11/site-packages/torch/fx/graph.py:1460: UserWarning: Node _lifted_tensor_constant1_1 target _lifted_tensor_constant1 _lifted_tensor_constant1 of  does not reference an nn.Module, nn.Parameter, or buffer, which is what 'get_attr' Nodes typically target
  warnings.warn(f'Node {node} target {node.target} {atom} of {seen_qualname} does '
Trunk recycles: 100%|████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 3/3 [00:24<00:00,  8.26s/it]
Diffusion steps: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 199/199 [02:00<00:00,  1.65it/s]
Score=0.915, writing output to /tmp/outputs/pred.model_idx_0.cif   
Score=0.915, writing output to /tmp/outputs/pred.model_idx_1.cif   
Score=0.915, writing output to /tmp/outputs/pred.model_idx_2.cif   
Score=0.915, writing output to /tmp/outputs/pred.model_idx_3.cif   
Score=0.916, writing output to /tmp/outputs/pred.model_idx_4.cif   

real	3m28.522s
user	2m15.999s
sys	1m31.049s

```

## Extended tests

This is the test protein that is apparently to long to use with the web-based version of Chai-1.

```
MHHHHHHSSGVDLGTENLYFQSNADNYKNVINRTGAPQYMKDYDYDDHQRFNPFFDLGAWHGHLLPDGPNTMGGFPGVALLTEEYINFMASNFDRLTVWQDGKKVDFTLEAYSIPGALVQKLTAKDVQVEMTLRFATPRTSLLETKITSNKPLDLVWDGELLEKLEAKEGKPLSDKTIAGEYPDYQRKISATRDGLKVTFGKVRATWDLLTSGESEYQVHKSLPVQTEINGNRFTSKAHINGSTTLYTTYSHLLTAQEVSKEQMQIRDILARPAFYLTASQQRWEEYLKKGLTNPDATPEQTRVAVKAIETLNGNWRSPGGAVKFNTVTPSVTGRWFSGNQTWPWDTWKQAFAMAHFNPDIAKENIRAVFSWQIQPGDSVRPQDVGFVPDLIAWNLSPERGGDGGNWNERNTKPSLAAWSVMEVYNVTQDKTWVAEMYPKLVAYHDWWLRNRDHNGNGVPEYGATRDKAHNTESGEMLFTVKKNALLRYLLDKDDKEETQSGLNNYARVVEKGQYDSLEIPAQVAASWESGRDDAAVFGFIDKEQLDKYVANGGKRSDWTVKFAENRSQDGTLLGYSLLQESVDQASYMYSDNHYLAEMATILGKPEEAKRYRQLAQQLADYINTCMFDPTTQFYYDVRIEDKPLANGCAGKPIVERGKGPEGWSPLFNGAATQANADAVVKVMLDPKEFNTFVPLGTAALTNPAFGADIYWRGRVWVDQFWFGLKGMERYGYRDDALKLADTFFRHAKGLTADGPIQENYNPLTGAQQGAPNFSWSAAHLYMLYNDFFRKQ
```